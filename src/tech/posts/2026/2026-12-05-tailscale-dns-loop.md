---
title: Tailscale 内网 DNS 死循环排查
date:  2026-12-05 20:00:00 +0800
---

## 背景与现象

在上一篇 [Homelab折腾总结（二）](./2026-11-13-homelab.md) 中，我将家里主路由换成了 GL.iNet MT5000（OpenWrt），并把内网 DNS 解析直接收口到了路由器自带的 dnsmasq 上。当前的网络环境大致如下：

- 内网网段为 `192.168.8.0/24`，主路由为 `192.168.8.1`；
- 路由器上同时运行了 dnsmasq、OpenClash（DNS 监听 `127.0.0.1:7874`）以及固件自带的 Tailscale，并开启了子网路由广播 `192.168.8.0/24`；
- 在路由器的 DHCP/DNS 中配置了自定义内网域名解析，将 `myhomelab.com` 指向内网服务器 `192.168.8.2`。

在家里局域网内访问 `http://myhomelab.com` 一切正常。但当我从外部网络通过 Tailscale 连接回家时，出现了一个很奇怪的现象：

- 直接通过 IP 访问 `http://192.168.8.2` 完全正常；
- 通过域名访问 `http://myhomelab.com` 却一直白屏，最终超时无响应。

最初怀疑是 Tailscale 没有配置 Split DNS，导致外部设备不知道要去家里路由器解析私有域名。但在 Tailscale 控制台补上 Split DNS（将 `myhomelab.com` 的解析指向 `192.168.8.1`）后，问题依旧没有解决。

## 排查思路与过程

### 1. 剥离变量：确认问题在路由还是 DNS

为了排除终端浏览器或缓存干扰，我直接在外网环境下用笔记本开启 Tailscale，用两条最基础的命令切分问题边界：

```shell
ping 192.168.8.1
nslookup myhomelab.com
nslookup myhomelab.com 192.168.8.1
```

结果非常明确：

- `ping 192.168.8.1` 正常连通，说明 Tailscale 隧道、子网路由以及发往路由器本机的基础通道都是通的；
- 两条 nslookup 命令均超时无结果。

::: tip 一个关键信号
nslookup 返回的是超时（Timeout），而不是立刻返回 NXDOMAIN（域名不存在）。这说明查询请求大概率已经被发往了 `192.168.8.1:53`，只是路由器侧没有回包——数据包要么被拦截丢弃，要么服务本身出了问题。
:::

至此，排查目标被精准收窄到路由器 `192.168.8.1` 的 53 端口 DNS 服务。

### 2. 检查常规配置：防火墙与「仅本地服务」

在 OpenWrt 上，外部通过 Tailscale 查询路由器 DNS 失败，最常见的两个静态配置坑是：

1. dnsmasq 默认开启了「仅本地服务（`localservice`）」，会静默丢弃来自非 `192.168.8.0/24` 网段（即 Tailscale `100.x.x.x`）的查询；
2. 防火墙拦截了来自 `tailscale0` 区域的入站（INPUT）请求。

逐一核对后发现：

- DHCP/DNS 中的「仅本地服务」已经是关闭状态（`option localservice '0'`）；
- 防火墙中 `tailscale0 => lan` 区域的入站数据已是「接受」，且前面 `ping 192.168.8.1` 能通也印证了入站通路正常。

表面配置全部正确，说明问题不在“配置规则”，而藏在运行时状态里。

### 3. 观测运行时指标：Recv-Q 爆满与单核打满

登录路由器终端，直接查看 53 端口监听与接收队列状态：

```shell
netstat -tulnp | grep :53
```

输出立刻暴露了极其反常的现象（节选关键行，IP 已脱敏）：

```text
tcp       34      0 192.168.8.1:53          0.0.0.0:*               LISTEN      4865/dnsmasq
tcp       33      0 100.x.x.x:53            0.0.0.0:*               LISTEN      4865/dnsmasq
udp   143616      0 127.0.0.1:53            0.0.0.0:*                           4865/dnsmasq
udp   213248      0 192.168.8.1:53          0.0.0.0:*                           4865/dnsmasq
udp   204288      0 100.x.x.x:53            0.0.0.0:*                           4865/dnsmasq
```

正常情况下，第二列 Recv-Q（内核 socket 接收队列积压字节数/连接数）应该恒为 0。而此时：

- `192.168.8.1:53` 和 `100.x.x.x:53` 的 UDP Recv-Q 分别堆到了 213 KB / 204 KB，已经顶到 Linux 内核默认的接收缓存上限（~212 KB）；
- `127.0.0.1:53` 也积压了 143 KB；
- 连 TCP 监听队列都积压了 33~34 个待处理连接。

接着用 top 看进程负载：

```text
 4865     1 dnsmasq  R     3184   0%  23% /usr/sbin/dnsmasq -C /var/etc/dnsmasq.conf.cfg01411c ...
```

MT5000 是四核处理器，单线程的 dnsmasq 持续处于运行态（R）并占用 21%~23% 的总 CPU——也就是说，dnsmasq 已经吃满了一整颗核，处于过载/死循环状态。

顺手查看 dnsmasq 实际生效的运行配置，也看到几条重要线索：

```ini
cache-size=0
domain=tailxxxxxx.ts.net
local=/lan/
server=127.0.0.1#7874
address=/myhomelab.com/192.168.8.2
```

### 4. tcpdump 抓包：捕获每秒数万包的 DNS 风暴

既然 dnsmasq 被打满了，直接在路由器上抓 53 端口的包看现场：

```shell
tcpdump -i lo port 53 -nn -c 10
```

结果触目惊心：

```text
19:20:12.345019 IP 100.x.x.x.33243 > 127.0.0.1.53: 33411+ [1au] PTR? lb._dns-sd._udp.tailxxxxxx.ts.net. (62)
19:20:12.345070 IP 100.x.x.x.33243 > 127.0.0.1.53: 33411+ [1au] PTR? lb._dns-sd._udp.tailxxxxxx.ts.net. (62)
19:20:12.345121 IP 100.x.x.x.33243 > 127.0.0.1.53: 33411+ [1au] PTR? lb._dns-sd._udp.tailxxxxxx.ts.net. (62)
...
10 packets captured
434 packets received by filter
136 packets dropped by kernel
```

短短不到 1 毫秒内就涌入了数百个完全相同的 DNS 查询包（相邻两包间隔仅 51 微秒，折合每秒数万包），连内核抓包缓存都来不及收，直接丢了 136 个包。

而且看源地址与目标地址：`100.x.x.x`（路由器自己的 Tailscale IP）疯狂向 `127.0.0.1:53`（路由器自己的 dnsmasq）发送同一个 `PTR? lb._dns-sd._udp.tailxxxxxx.ts.net.` 查询。

同时在 `192.168.8.1:53` 上抓包也证实：不止外部 Tailscale 查询超时，连家里局域网设备发往 `192.168.8.1:53` 的正常 DNS 查询同样大量没有回包。

### 5. 顺藤摸瓜：揪出真正的注入源

看到 `server=127.0.0.1#7874`，起初怀疑是 OpenClash 的 DNS 配置或者防火墙劫持把请求打回了 `127.0.0.1:53`。但核查后发现：

- OpenClash 的 `dns:` 段仅配置了公共 DoH（alidns / doh.pub），没有任何指向路由器本机或 `100.100.100.100` 的规则；
- 防火墙规则中也没有把 53 端口劫持回环的配置。

问题重新回到 dnsmasq 自身。翻看 `/tmp/etc/dnsmasq.conf.*` 顶部，发现它额外引入了 `/etc/dnsmasq.conf`。打开这个文件，在最后一行终于找到了罪魁祸首：

```ini
server=/ts.net/100.100.100.100
```

但我印象中从未手动改过 `/etc/dnsmasq.conf`，也没把 DHCP 的本地域名改成过 `tailxxxxxx.ts.net`。继续检索 GL.iNet 固件自带的 Tailscale 启动脚本 `/usr/bin/gl_tailscale`，真相大白：

```shell
118: if [ "$suffix" != "$current_domain" ]; then
119:     uci set dhcp.@dnsmasq[0].domain="$suffix"
...
141: rule_exist=$(grep "ts.net/100.100.100.100" /etc/dnsmasq.conf)
...
151:     echo "server=/ts.net/100.100.100.100" >> /etc/dnsmasq.conf
...
331: timeout 10 /usr/sbin/tailscale up --reset --accept-routes $param --timeout 3s --accept-dns=false > /dev/null
```

原来这是 GL.iNet 固件为了“开箱即用”自动做的动作：启用 Tailscale 时，脚本会自动将 DHCP 的搜索域改为 `tailxxxxxx.ts.net`，并向 `/etc/dnsmasq.conf` 注入 `server=/ts.net/100.100.100.100`，试图让局域网设备也能直接解析 Tailscale 的 MagicDNS 域名。

## 根因分析：死循环是如何产生并拖垮内网解析的

整件事并不是单一错误，而是四个条件叠加在一起形成的连锁雪崩：

```mermaid
flowchart TD
    A["苹果设备连入局域网\n收到 DHCP 搜索域 tailxxxxxx.ts.net"] -->|"发起 Bonjour/DNS-SD 查询\nPTR lb._dns-sd._udp.tailxxxxxx.ts.net"| B["路由器 dnsmasq (127.0.0.1:53)\ncache-size=0, local=/lan/ 未拦截"]
    B -->|"命中 /etc/dnsmasq.conf\nserver=/ts.net/100.100.100.100"| C["经 tailscale0 发往 100.100.100.100:53\n源 IP 为路由器 Tailscale IP"]
    C -->|"回环打回 127.0.0.1:53\n约 55 微秒一跳，每秒数万包"| B
    B -->|"单核 100% 满载\nUDP Recv-Q 爆满 (~212 KB)"| D["内核直接丢弃新到达的 UDP/53 包"]
    E["外部 Tailscale 客户端\n经 Split DNS 查询 myhomelab.com → 192.168.8.1:53"] --> D
    D --> F["无回包 → nslookup 超时 → 网页白屏"]
```

拆解来看，具体影响链路如下：

1. 触发源（Apple Bonjour / DNS-SD）：
   GL.iNet 脚本把 DHCP 的 `domain` 改成了 `tailxxxxxx.ts.net`，但 dnsmasq 的 `local=/lan/` 只在本地拦截 `.lan`。局域网里的 iPhone、Mac 拿到搜索域后，会按照 Bonjour 规范自动查询 `lb._dns-sd._udp.tailxxxxxx.ts.net`（用于发现局域网内的共享服务）。
2. 回环路径（`server=/ts.net/100.100.100.100`）：
   dnsmasq 收到上述查询后，命中 `/etc/dnsmasq.conf` 末尾的 `server=/ts.net/100.100.100.100`，通过 `tailscale0` 网卡发出请求（源 IP 变成路由器的 Tailscale IP）。在当前路由器与代理插件并存的环境下，该请求又被打回了 `127.0.0.1:53`（dnsmasq 自身），再次命中同一条规则。
3. 放大器（`cache-size=0`）：
   由于配合 OpenClash 运行，dnsmasq 关闭了缓存，没有任何节流缓冲，同一个包在路由器本机内存里以几十微秒一跳的速度疯狂循环，演变成每秒数万包的 DNS 风暴。
4. 最终影响（为什么 IP 能通，自定义域名却白屏超时）：
   - 纯 IP 访问（`http://192.168.8.2`）完全不经过 dnsmasq，只走 Tailscale 子网转发，因此畅通无阻；
   - 域名访问（`http://myhomelab.com`）依赖 Tailscale Split DNS 向 `192.168.8.1:53` 发起查询。哪怕这条记录本可直接命中 dnsmasq 本地的 `address=/myhomelab.com/192.168.8.2`，但此时 dnsmasq 已经单核 100% 满载、所有 53 端口的内核 UDP Recv-Q 全部溢出，新进来的正常 DNS 查询包在到达 dnsmasq 之前就被内核直接丢弃了。
   - 结果不仅外部客户端解析超时、浏览器持续白屏，连局域网内其他设备的正常 DNS 请求也受到了牵连。

## 修复与验证

定位清楚之后，修复本身非常简单：

1. 配置 Tailscale Split DNS：在 Tailscale 控制台将 `myhomelab.com` 的 Nameserver 指向 `192.168.8.1`（并确认路由器 DHCP/DNS 已关闭「仅本地服务」、防火墙允许 `tailscale0` 入站）；
2. 恢复 DHCP 本地域名：在 OpenWrt 的「网络 → DHCP/DNS」中将本地域名改回 `lan`；
3. 注释掉 `/etc/dnsmasq.conf` 中的回环规则并重启 dnsmasq：

```shell
sed -i 's|^server=/ts.net/100.100.100.100|#server=/ts.net/100.100.100.100|' /etc/dnsmasq.conf
/etc/init.d/dnsmasq restart
```

::: tip 为什么选择「注释」而不是直接「删除」？
结合前面看到的 `/usr/bin/gl_tailscale` 第 141 行逻辑：

```shell
rule_exist=$(grep "ts.net/100.100.100.100" /etc/dnsmasq.conf)
```

脚本仅用 grep 判断该字符串是否存在来决定是否追加。保留注释行 `#server=/ts.net/100.100.100.100` 刚好能命中 grep，让脚本误以为规则已经存在，从而避免路由器重启后再次自动写入。唯一需要注意的是，如果在管理页面手动点「关闭 Tailscale」，脚本里的 sed 会把整行（含注释）删掉，重新开启时就会再次写入，届时重新注释即可。
:::

重启 dnsmasq 后立刻复查状态：

```text
30672     1 dnsmasq  S     3100   0%   0% /usr/sbin/dnsmasq ...
```

```text
tcp        0      0 192.168.8.1:53          0.0.0.0:*               LISTEN      30672/dnsmasq
udp        0      0 127.0.0.1:53            0.0.0.0:*                           30672/dnsmasq
udp        0      0 192.168.8.1:53          0.0.0.0:*                           30672/dnsmasq
udp        0      0 100.x.x.x:53            0.0.0.0:*                           30672/dnsmasq
```

dnsmasq CPU 瞬间降回 0%（空闲态 S），所有 53 端口的 Recv-Q 全部归 0。外部设备通过 Tailscale 执行 `nslookup myhomelab.com` 秒级返回 `192.168.8.2`，浏览器访问完全恢复正常。

## 复盘与思考

1. **配置“看起来全对”，不代表运行时健康**。这次排查里，防火墙、子网路由、`localservice`、`address=` 解析规则本身全都没错，只看静态配置很容易陷入死胡同。真正打破僵局的，是 netstat 的 Recv-Q、top 的 CPU 占比以及 tcpdump 抓包这些运行时观测数据。
2. **善用二分法剥离变量**。当一条请求经过终端、隧道、路由器、防火墙、DNS、Web 服务多个环节时，最忌讳在单一环节里凭感觉反复改配置。用最简单的 ping 和 nslookup 切一刀，几秒钟就能确定问题到底出在客户端还是服务端。
3. **警惕“自动帮你配好”的黑盒逻辑**。在上一篇里我提到组网要尽量追求「高内聚、低耦合」。厂商固件自带的自动化脚本（如 `/usr/bin/gl_tailscale`）在纯净环境下确实省心，但一旦和 OpenClash 这类同样会深度介入 DNS 链路的组件叠加，隐式改写配置的行为就很容易制造出极难察觉的副作用。出问题时多看一眼实际生成的运行时配置和启动脚本，往往能省下大量弯路。
