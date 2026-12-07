# argo-node

把一台 VPS 变成**只经 Cloudflare 隧道可达**的出口节点。公网不开放任何端口，代理入口只监听 `127.0.0.1`。

适用场景：机器 IP 被针对、需要一个干净入口，或者不想暴露源站 IP。**不解决线路质量问题**——落点由 BGP 决定，不归这个脚本管。

## 用法

```bash
curl -fsSL https://raw.githubusercontent.com/comegome/Argo-Node/main/argo-node.sh -o /tmp/argo-node.sh
sudo bash /tmp/argo-node.sh
```

装好之后本机会留下 **`argonode`** 快捷命令（`/usr/local/bin/argonode` → `/usr/local/bin/argo-node.sh`），以后直接：

```bash
sudo argonode            # 进菜单：检查 / 出站地址族 / 卸载重装
sudo argonode --version  # 看版本戳
```

**不要用 `curl | bash`**。脚本是交互式的，管道会让 `read` 直接读到 EOF，拿不到你输入的域名和 token。

需要：Linux + systemd、root、`curl`、`python3`。`cloudflared` 和 `sing-box` 缺了会自动装；已装的话直接用（`/usr/bin` 或 `/usr/local/bin` 都行，unit 里写的是实际路径）。

## 流程

1. **运行脚本**，确认后自动装依赖（cloudflared + sing-box）
2. **CF 控制台建隧道**：Cloudflare → Tunnels → 创建隧道 → 复制令牌粘给脚本（直接粘整条 `cloudflared`/`docker` 命令也行，脚本会自己提取）
3. **脚本先起隧道验证令牌**：连不上就直接回滚退出，不会让你白跑面板
4. **脚本写本地入口**：优先 `2080`（被别的进程占着就顺延 2081、2082…；安装中断后重跑会沿用自己占着的那个端口），只监听 `127.0.0.1`
5. **添加路由**：在隧道页面把脚本给的 `http://127.0.0.1:2080` 粘进 Service URL，Path 留空，并选一个公共主机域名
6. **回脚本输入那个主机名**，脚本启动隧道并校验

端口固定是为了重跑不换号——中途退出重来，面板里填的地址依然有效。

状态驱动，没有子命令：

```
未安装      → 安装流程 → 自动校验
已安装      → [c] 检查   [s] 出站地址族   [r] 卸载重装   [u] 只卸载
```

## 出站地址族

落地机连目标网站时优先哪个地址族，装在 `node.json` 的 `outbound_strategy`，菜单 `[s]` 切换：

| 取值 | 含义 |
|---|---|
| `""`（默认） | 不干预，内核按解析到的地址顺序拨号 |
| `prefer_ipv6` | 目标有 AAAA 就走 v6，v6 不通再回退 v4 |
| `prefer_ipv4` | 目标有 A 就走 v4，v4 不通再回退 v6 |
| `ipv4_only` | 只拨 IPv4 |

渲染出来就三个字段，缺一不可（sing-box 1.14 已删除 outbound 上的 `domain_strategy`）：

```json
{"dns": {"servers": [{"type": "local", "tag": "local"}]},
 "route": {"default_domain_resolver": "local"},
 "outbounds": [{"type": "direct", "domain_resolver": {"server": "local", "strategy": "prefer_ipv6"}}]}
```

- **只动 `direct` 出站**：入口监听、uuid、ws path、端口都不变，客户端不用重导订阅。
- **空值不产生任何字段**：老装的机器（`node.json` 里没有这个键）读出来是空串，渲染结果与升级前逐字节等价。
- 切 `prefer_ipv6` 前脚本会探一次本机 v6 出网（`curl -6 ipv6.icanhazip.com`），没有就提示并二次确认——`prefer_ipv6` 本身会回退 v4，不会把节点弄断。
- 改配置前备份到 `backup/`，`sing-box check` 不过就还原且不动运行中的服务；重启后服务起不来也会自动回滚。
- 验证：经本节点访问 `https://www.cloudflare.com/cdn-cgi/trace`，看 `ip=` 是 v4 还是 v6。

## 校验分三层

| 层 | 判据 | 失败含义 |
|---|---|---|
| 隧道 | `systemctl is-active` + journal 里 `Registered tunnel connection` 计数 | token 无效，或 cloudflared 起不来 |
| 域名 | `dig @1.1.1.1` 解析结果落在 Cloudflare IP 段内 | 没加 Public Hostname，或被 zone 的泛解析 `*` 抢走 |
| 握手 | `curl --http1.1` 带 Upgrade 头请求 `https://域名/path`，**400 或 101 都算通** | 404=path 不匹配，502/503=面板端口错，530=隧道没连上（CF 1033） |

400 是 sing-box 拒绝非真正的 ws 握手，说明请求已经穿过隧道到达本机——这正是我们想确认的。

## 落盘

```
/etc/argo-node/                 # 700，状态目录
/etc/argo-node/node.json        # 600，安装期常量：host / port / uuid / path / outbound_strategy
/etc/argo-node/tunnel.env       # 600，tunnel token
/etc/argo-node/sing-box.json    # 600，本机自己的 sing-box 配置（含 UUID）
/etc/argo-node/backup/          # 700，改配置前的备份（文件 600）
/etc/systemd/system/sing-box-argo.service
/etc/systemd/system/cloudflared-argo.service
```

除这几处外不写任何东西。`cloudflared` 与 `sing-box` 二进制是共享依赖，卸载时不删。

**不碰 `/etc/sing-box/config.json`**：Simple-Box 之类的脚本按自己的 `env.conf` 重写那份配置，把 inbound 追加进去会静默消失。本脚本用独立实例（`sing-box-argo.service` + 自己的配置文件），两者可以并存。

旧版本（≤ 2026-11-26）把 inbound 追加在共享配置里；新版本首次运行会自动把它迁到 `/etc/argo-node/sing-box.json` 并从共享配置里摘掉，然后重启共享实例释放端口。

## 卸载

跑脚本选 `u`，本地会清干净（inbound 移除、unit 删除、状态目录删除）。

**面板里还要手动删两样**：隧道本身、对应的 CNAME 记录。模式 A 不持有 CF API 凭证，脚本删不了远端。

## 性能

隧道默认走 **HTTP/2** 而不是 QUIC。同一台 1 核机器、同一份 100MB 传输实测：

| 协议 | 吞吐 | cloudflared CPU | 单位开销 |
|---|---|---|---|
| QUIC | 32 Mbps | 11.97s | 114 ms/MB |
| HTTP/2 | 36 Mbps | 7.48s | 71 ms/MB |

HTTP/2 省约 38% 的 CPU，吞吐还略高。瓶颈在 cloudflared 而不是 sing-box——同样 100MB，sing-box 只花 0.6–0.7 秒，cloudflared 要 7 秒左右。

`GOGC=200` 也试过，只快 3%，属于噪声，没加。

如果落地机到 CF 的链路丢包严重（不是带宽问题），可以改回 QUIC：把 unit 里的 `--protocol http2` 去掉即可，UDP 的重传策略在丢包环境下更好。

## 客户端配置

脚本不再打印整份 YAML，只给**完整模版的 raw 链接**和这台机器的连接参数：

```
https://raw.githubusercontent.com/comegome/raw-files/main/s/argo.yaml
```

那份文件是机队唯一的客户端配置真源（TUN `mips` + bbr、fake-ip 分层 DNS、sniffer、全量分流规则，以及所有 argo 节点）。新装完一台机器，把脚本打印的 `name / server / port / uuid / ws path` 抄进它的 `proxies` 段就行。

以前脚本内嵌的「最小配置」已删除：和机队标准双份维护必然会走样（比如一份开了 mips+bbr、另一份还是 system 栈），客户端表现不一致还难查。

## 安全

- 仓库里没有任何密钥。token 是运行时输入的，只存在目标机 `/etc/argo-node/tunnel.env`（600）
- 状态目录 `700`，配置与备份一律 `600`：同机的其它本地用户读不到 token 和 UUID
- 不开放任何公网端口，代理入口只在回环
- 修改 sing-box 配置前先备份，`sing-box check` 失败自动还原并退出

## 已知限制

- **一个隧道只挂一台机器**。同一隧道挂两台，请求会在连接器之间轮询，两条链路一起变慢
- **本机 DNS 缓存会骗人**。zone 里有 `*` 泛解析时，加完 Public Hostname 后本机仍可能返回旧 IP。脚本已用 `dig @1.1.1.1` + `curl --resolve` 绕开；客户端侧（macOS）需要 `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`
- **CF 前置有固有延迟**。中国方向常被 BGP 甩到 LAX/AMS，首字节 0.5–3s 都可能。要低延迟请直连 Reality/Hy2

## License

MIT
