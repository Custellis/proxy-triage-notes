# Proxy link triage notes / 代理链路排障笔记

Layer-by-layer triage for a VLESS+Reality or Hysteria2 link that "just stopped working".
一条 VLESS+Reality 或 Hysteria2 链路"突然不通"时的分层排查顺序。

## 0. Frame the question first / 先定问题

Do not start by editing the server config. First decide which layer is broken: the box, the path, the handshake, or the client.
不要一上来就改服务端配置。先把问题定位到某一层：机器、链路、握手、还是客户端。

## 1. Use the second link on the same box as a control / 用同机另一条链路做对照

If the same server serves UDP 443 (Hysteria2) and that link works, the box, the panel and the subscription are fine, and the problem sits in the TCP path or in Reality itself. If both links are dead, suspect the box or the account, not the protocol.
同一台服务器上如果 UDP 443（Hysteria2）可用，说明机器、面板、订阅都没有问题，故障在 TCP 链路或 Reality 本身；两条链路同时不通，就别怀疑协议，先怀疑机器与账号。

```bash
ss -lntup | grep -E ':(443)\b'          # both listeners alive?
systemctl status xray hysteria-server   # service state
```

## 2. Domain vs bare IP / 域名与直连 IP 分开测

Two clients, same keys: one uses the node domain, one uses the server IP directly. Domain fails while IP works means DNS resolution or a cached stale record; both fail means the path or the config.
两个客户端、同一套密钥：一个用节点域名，一个直接填服务器 IP。只有域名失败＝DNS 或缓存记录过期；两个都失败＝链路或配置。

```bash
dig +short <node-domain>            # what does DNS actually return
curl -sI https://<node-domain> | head -3
```

## 3. Confirm the decoy site still negotiates TLS 1.3 / 确认伪装站仍能协商 TLS 1.3

Reality borrows the target site's certificate chain. If that site drops TLS 1.3, or the region can no longer reach it, the handshake fails while the panel still looks healthy. Test from the node itself, not from your laptop.
Reality 借用伪装站的证书链。伪装站不再支持 TLS 1.3、或节点自己都连不上它，握手就会失败，而面板看起来一切正常。必须在节点机上测，不要在本机测。

```bash
openssl s_client -connect <decoy-host>:443 -servername <decoy-host> -tls1_3 </dev/null 2>&1 | grep -E 'Protocol|Verify return code'
```

Expected: `Protocol : TLSv1.3` and `Verify return code: 0`. Anything else, replace the decoy and change `sni` and `reality_server_addr` together — changing only one of them produces a client-side timeout, which reads exactly like a blocked link.
期望看到 `Protocol : TLSv1.3` 与 `Verify return code: 0`。不是这个结果就换伪装站，并且 `sni` 与 `reality_server_addr` 必须同时改——只改一个的表现是客户端超时，看起来和"被墙"一模一样。

## 4. Watch packets before you blame the network / 先抓包再下"被墙"的结论

```bash
tcpdump -ni any 'tcp port 443 and host <client-ip>' -c 50
```

Read the pattern instead of the log line:
看模式，而不是只看一行日志：

- SYN arriving, no SYN-ACK back → the box or its firewall is dropping it. Check `nft list ruleset` / `iptables -S`.
  SYN 到了但没有 SYN-ACK → 机器或防火墙在丢包，查 `nft list ruleset`、`iptables -S`。
- SYN arriving and SYN-ACK going out, client still failing → the handshake layer (SNI, Reality keys, TLS 1.3) is the suspect.
  SYN 到了、SYN-ACK 也回了，客户端仍失败 → 问题在握手层（SNI、Reality 密钥、TLS 1.3）。
- Nothing arriving at all → the path upstream is filtering, and no amount of server-side tuning will help.
  一个包都没到 → 上游在过滤，服务端再怎么调都没用。

## 5. Client-side format, not just the URL / 客户端格式也要核

The panel picks a subscription format from the User-Agent: v2rayN gets base64 plaintext, Clash-family clients get Clash YAML. Opening the subscription URL in a browser proves nothing about what the client actually received.
面板按 UA 决定订阅格式：v2rayN 拿 base64 明文，Clash 系拿 Clash YAML。在浏览器里能打开订阅地址，并不能证明客户端拿到的就是对应格式。

```bash
curl -s -A 'v2rayN/6.31' '<sub-url>' | head -c 40     # expect base64
curl -s -A 'clash-verge/v2.0' '<sub-url>' | head -c 40 # expect 'proxies:'
```

## 6. Order of operations / 处置顺序

Box → path → handshake → client. Fix one layer, retest, then move on. Changing several layers at once means you no longer know which change fixed it.
机器 → 链路 → 握手 → 客户端。一次只改一层，改完立刻复测再进下一层；同时改多层，最后就不知道是哪一处修好的。

## What this note is not / 这篇不是什么

It is not a promise that any link stays reachable. It is the order in which to look, so that a failure gets diagnosed instead of guessed.
这不是"链路永不失效"的承诺，只是一套排查顺序，让故障被诊断出来，而不是靠猜。

---

Written while operating TutelaLine, a subscription-based network-access service. The measurements behind these steps come from multiple independent deployments; your numbers will differ.
本文写于运营 TutelaLine 的过程中。文中结论来自多套独立部署的实测，你的环境数值会有差异。


TutelaLine is a subscription-based network-access service: VLESS+Reality and Hysteria2 on the same host, a self-service panel, a subscription link and QR code issued right after signup, and a 1 GB / 24 h trial with no card required — [tutelaline.xyz](https://tutelaline.xyz)

本文来自 TutelaLine（订阅制网络接入服务）：VLESS+Reality 与 Hysteria2 同机双协议、自助面板、注册即得订阅链接与二维码、1 GB / 24 小时试用免信用卡 —— [tutelaline.xyz](https://tutelaline.xyz)
