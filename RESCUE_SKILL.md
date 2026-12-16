# RESCUE_SKILL · 自建新加坡 VPS 断网急救手册（DeepSeek Harness 专用）

> **适用场景**：外网代理中断，导致依赖外网的模型/工具无法连接，用户在国内直连环境下调用 **DeepSeek Harness** 接手排查与恢复。
> **核心原则**：先读本机账本 → 先破代理死锁 → 四级精准诊断 → 不行再换新机（先开后删）→ 全量校验后恢复。

---

## 0. 绝对禁区（接手前必读）

1. **严禁直接运行或依赖外网代理做诊断**：本机处于断网状态时，`curl` / Python 默认可能走环境变量或 `127.0.0.1:7899` 死代理。所有直连检测必须强制绕过代理（`curl.exe --noproxy "*"` 或 Python `urllib.request.ProxyHandler({})`）。
2. **严禁使用第三方机场（如「狗狗加速」）做兜底**：用户已明确弃用第三方机场，只保留 `狗狗加速.com` 策略组名供现有 `rules:` 引用，内部必须直接指向 `"🇸🇬新加坡-自建VPS"`。
3. **严禁在 VPS 上开 SS2022 或 8443 等非 443 端口**：只允许开 `22/tcp`（SSH）和 `443/tcp`（VLESS + Reality），否则极大概率几小时内被 GFW 封死 IP。
4. **严禁直接脚本覆盖 `D:\360\clash\mihomo\config.yaml`**：必须先备份、写 `config.test.yaml`（UTF-8 无 BOM）、用 `verge-mihomo.exe -t` 看到 `test is successful` 后才能覆盖正式文件。
5. **硬地区约束**：VPS 机房必须是 **Singapore（SG）**，不可换成日本/美国（会触发用户 AI 账号风控）。

---

## 1. 本机资产与文件地图（东西都在哪）

| 用途 | 本机路径 | 说明 |
|---|---|---|
| **真实凭据账本（首要读取）** | `E:\antigravity\新加坡VPS代理修复\LOCAL_STATE.json` | 含当前 VPS IP、SSH 密码、UUID、Reality 公私钥、ShortId、SNI（**勿上传公开 Git**） |
| **急救与部署 Skill 仓库** | `E:\antigravity\新加坡VPS代理修复\skill-self-host-vps\` | 含本文件 `RESCUE_SKILL.md` 与 `SKILL.md`（公开 Gitee 仓库，**严禁提交密码/密钥**） |
| **自救与部署脚本目录** | `E:\antigravity\新加坡VPS代理修复\src\` | 含 `setup_vps.py`、`probe_mihomo.py`、`verify_proxy.ps1`、`rescue_vps.py` |
| **Vultr API 配置（可选）** | `E:\antigravity\新加坡VPS代理修复\config.env` | 若已填真实 `VULTR_API_KEY`，可直接调 `https://api.vultr.com/v2` 全自动换机 |
| **客户端交付成品目录** | `E:\antigravity\新加坡VPS代理修复\out\` | 含 `iphone-singbox.json`、`iphone-vless-uri.txt`、`mihomo-node.yaml` |
| **mihomo 内核与配置** | `D:\360\clash\Clash Verge\verge-mihomo.exe` | 运行目录 `D:\360\clash\mihomo\`，配置 `config.yaml`，代理 `7899`，控制 API `9099` |
| **看门狗守护机制** | `D:\360\clash\mihomo\guard.ps1` | 计划任务 `MihomoGuard` 每分钟检查 `7899`，在线就会把系统代理 `ProxyEnable` 设为 `1` |

**第一步动作**：立刻读取 `E:\antigravity\新加坡VPS代理修复\LOCAL_STATE.json` 获取当前服务器的 IP、root 密码和 Reality 参数。

---

## 2. 断网破死锁（为什么连 Vultr 都打不开 & 怎么 5 秒解开）

### 为什么进不去 `https://my.vultr.com`？
`my.vultr.com` 在国内通常直连可达，打不开往往是因为：**VPS 挂掉时 `verge-mihomo.exe` 仍在监听 `7899`，`guard.ps1` 一直维持 Windows 系统代理 `ProxyEnable=1`，而浏览器把 Vultr 流量送进了死掉的代理。**

### 5 秒解开浏览器直连（仅当用户打不开 Vultr 控制台时执行）
```powershell
# 1. 先暂停看门狗，防止它 1 分钟后又把系统代理打开
Disable-ScheduledTask -TaskName "MihomoGuard" -ErrorAction SilentlyContinue

# 2. 关闭 Windows 系统代理（立刻恢复浏览器直连）
$reg = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings'
Set-ItemProperty -Path $reg -Name ProxyEnable -Value 0 -Type DWord
```
> 修好代理后，记得恢复：`Enable-ScheduledTask -TaskName "MihomoGuard"` 并把 `ProxyEnable` 设回 `1`。
> （注：正式 `config.yaml` 的 `rules:` 中已建议保留 `'DOMAIN-SUFFIX,vultr.com,DIRECT'` 和 `'DOMAIN-SUFFIX,digitalocean.com,DIRECT'`。）

---

## 3. 30 秒四级诊断流程（严禁不查原因直接换机）

按顺序执行以下命令，定位到底死在哪一层：

```powershell
# 从 LOCAL_STATE.json 读出当前 IP（记为 $VPS_IP）
$state = Get-Content 'E:\antigravity\新加坡VPS代理修复\LOCAL_STATE.json' -Raw | ConvertFrom-Json
$VPS_IP = $state.vps.ip

# Level 1: 本地 mihomo 是否活着、策略组是否指向自建节点
curl.exe -s --noproxy "*" --max-time 4 http://127.0.0.1:9099/version
python -c "import json,urllib.request; d=json.loads(urllib.request.urlopen('http://127.0.0.1:9099/proxies',timeout=4).read()); print({g:d['proxies'][g].get('now') for g in ('狗狗加速.com','🔥ChatGPT') if g in d['proxies']})"

# Level 2: 本机直连 VPS 的 22 和 443 端口（绕过一切代理）
python -c "import socket; [print(p, 'OPEN' if not socket.create_connection(('$VPS_IP',p),4).close() else '') for p in (22,443)]"
```

### 诊断分支决策表

| 现象 | 根因 | 处理方式 |
|---|---|---|
| **Level 1 失败**（9099 不通 / 进程不在 / 策略组指错） | 本地 `mihomo` 挂了或配置错 | 检查 `guard.log`，用 `verge-mihomo.exe -t` 校验 `config.yaml` 并重启内核，通过 API 把 `狗狗加速.com` 与 `🔥ChatGPT` 切回 `"🇸🇬新加坡-自建VPS"` |
| **Level 2：`22` 通、`443` 通** | IP 没被墙，是服务端 `xray` 挂了、时间漂移或本机/手机配置问题 | SSH 连上去查 `systemctl status xray`、`journalctl -u xray -n 30`、`timedatectl status`，重启或修正配置即可（**不用换机**） |
| **Level 2：`22` 通、`443` 不通** | 可能是 `ufw` 没放行 443、`xray` 未监听，或 GFW 单封 443 | SSH 查 `ss -tlnp \| grep 443` 和 `ufw status`；若服务正常仍超时，说明单端口被封，按第 4 节换 IP |
| **Level 2：`22` 和 `443` 全超时** | 若刚高并发触发 GFW 180 秒冷却，等 3 分钟复测会恢复；若超 5 分钟仍全超时（且用手机热点测也超时），说明 **IP 已被 GFW 彻底封死** | **必须换新机/新 IP**，按第 4 节执行 |
| **能通但很慢**（Level 1/2 都正常，网页能开但 TTFB 1–3 s、下载 <1.5 MB/s） | 先 `ping $VPS_IP` 看 RTT/丢包、`tracert -d $VPS_IP` 看路由；RTT ~390 ms、丢包 20–30% 且经 `218.30.x`/`63.218.x`（PCCW）绕美 = 晚高峰国际出口拥堵，不是故障。查 `uptime`、`systemctl is-active xray hysteria-server`、服务器本机 `curl speed.cloudflare.com` 正常即服务器无恙 | 无可调参数：不要为此改 DNS（日志里 `no such host` 先用 1.1.1.1/8.8.8.8 交叉查，rcode=3 即域名已下线）也不要调低 hysteria2 申报带宽（实测 150 Mbps 申报 1.07 MB/s > 20 Mbps 0.82 > BBR 0.64）。电脑/手机切 `🇸🇬新加坡-自建VPS(hy2)`（晚高峰 VLESS 仅 ~0.1 MB/s），等 23:00 后复测 |

---

## 4. 换新机与重装完整 SOP

### 4.1 换 IP 铁律：先开新机，验货通过后再删旧机
> **绝对不要先删旧机再新建！** Vultr 刚销毁的死 IP 极易被重新分配回来，且回收站里有很多上一任留下的「二手脏 IP」。

- **方式 A（全自动，当 `config.env` 已填真实 `VULTR_API_KEY`）**：
  直接运行 `python E:\antigravity\新加坡VPS代理修复\src\rescue_vps.py`（会自动直连 `https://api.vultr.com/v2` 开 `sgp / vc2-1c-1gb / os_id=2284`，本机直连测 `22` 端口验货，抽到脏 IP 自动保留占位再抽下一台，拿到干净 IP 后自动销毁旧机与脏机）。
- **方式 B（引导用户后台开新机）**：
  1. 确认已破代理死锁，让用户登录 `https://my.vultr.com` → **Deploy New Server** → **Cloud Compute (Shared CPU)** → **Singapore** → **Ubuntu 24.04 LTS x64** → **\$5/mo (`vc2-1c-1gb`)** → **不勾选 IPv6** → Deploy。
  2. 拿到新 IP 后，**Harness 先从本机直连测试 `(new_ip, 22)`**（用 Python `socket.create_connection((new_ip, 22), 5)`）。若超时超过 2 分钟，说明抽到了二手脏 IP，让用户保留它别删、直接再开一台，直到 `22` 端口直连秒通。
  3. 确认新 IP 可直连 SSH 后，**立刻提醒用户把旧死机和抽废的脏机器执行 `Server Destroy` 销毁停费**。

### 4.2 服务端部署标准（Xray v26.7.28 + 纯 443 Reality）

> **关键兼容坑**：
> 1. Xray `v26.9.8+` 在服务端强制校验 `X25519MLKEM768`，会导致 iPhone `sing-box` 等客户端握手失败；因此服务端必须锁定 **`v26.7.28`**，并在 `realitySettings` 显式加 `"minClientVer": "1.0.0"`。
> 2. 伪装目标禁用 `www.microsoft.com` 和 `www.apple.com`（Xray 官方告警易招致 GFW 封锁），统一使用 **`addons.mozilla.org:443`**（新加坡本地 Fastly TLS 1.3 节点，无告警）。
> 3. `outbounds` 必须配 `"domainStrategy": "UseIPv4"`，且系统关闭 IPv6、开启 BBR。

用 Python `paramiko` 生成全新参数并部署（或更新 `tmp\params.json` 后运行 `setup_vps.py`）：

1. **基础环境 + 时钟同步 + BBR + 关 IPv6**：
   ```bash
   export DEBIAN_FRONTEND=noninteractive
   timedatectl set-timezone Asia/Shanghai && timedatectl set-ntp true
   apt-get update -y && apt-get install -y curl wget unzip socat jq openssl ca-certificates
   cat <<'EOF' > /etc/sysctl.d/99-xray-opt.conf
   net.core.default_qdisc=fq
   net.ipv4.tcp_congestion_control=bbr
   net.ipv6.conf.all.disable_ipv6=1
   net.ipv6.conf.default.disable_ipv6=1
   net.ipv6.conf.lo.disable_ipv6=1
   EOF
   sysctl --system
   ```
2. **安装 Xray `v26.7.28`**：
   ```bash
   bash -c "$(curl -4 -fsSL https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install --version v26.7.28
   ```
3. **写入 `/usr/local/etc/xray/config.json`**：
   ```json
   {
     "log": { "loglevel": "warning" },
     "inbounds": [
       {
         "listen": "0.0.0.0",
         "port": 443,
         "protocol": "vless",
         "settings": {
           "clients": [{ "id": "<UUID>", "flow": "xtls-rprx-vision" }],
           "decryption": "none"
         },
         "streamSettings": {
           "network": "tcp",
           "security": "reality",
           "realitySettings": {
             "show": false,
             "dest": "addons.mozilla.org:443",
             "xver": 0,
             "serverNames": ["addons.mozilla.org"],
             "privateKey": "<PRIVATE_KEY>",
             "minClientVer": "1.0.0",
             "shortIds": ["<SHORT_ID>"]
           }
         },
         "sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"] }
       }
     ],
     "outbounds": [
       { "protocol": "freedom", "tag": "direct", "settings": { "domainStrategy": "UseIPv4" } },
       { "protocol": "blackhole", "tag": "block" }
     ]
   }
   ```
4. **校验、启动与防火墙（仅放行 22/443）**：
   ```bash
   /usr/local/bin/xray run -test -config /usr/local/etc/xray/config.json
   systemctl enable xray && systemctl restart xray
   ufw allow 22/tcp && ufw allow 443/tcp && ufw --force enable && ufw reload
   ```

### 4.3 电脑端 mihomo 安全更新（4/6/8 空格缩进 + `-t` 校验）

1. 先在隔离端口 `17899` 跑 `python E:\antigravity\新加坡VPS代理修复\src\probe_mihomo.py` 验证握手。
2. 备份 `D:\360\clash\mihomo\config.yaml`（**必须带时间戳独立备份**，如 `config.yaml.bak-YYYYMMDD-HHMM`，不得复用旧备份名），在 `config.test.yaml`（UTF-8 **无 BOM**）中按精确缩进更新 `"🇸🇬新加坡-自建VPS"`（**注意必须带 `support-x25519mlkem768: true`**；新增定向分流规则若需锁区，必须直接指 `"🇸🇬新加坡-自建VPS"` 单节点，不得指向含多国节点的大组）：
   ```yaml
   proxies:
       - name: "🇸🇬新加坡-自建VPS"
         type: vless
         server: <NEW_VPS_IP>
         port: 443
         uuid: <NEW_UUID>
         network: tcp
         tls: true
         udp: true
         flow: xtls-rprx-vision
         servername: addons.mozilla.org
         reality-opts:
           public-key: <NEW_PUBLIC_KEY>
           short-id: <NEW_SHORT_ID>
           support-x25519mlkem768: true
         client-fingerprint: chrome
   ```
3. 强制校验：
   ```powershell
   & 'D:\360\clash\Clash Verge\verge-mihomo.exe' -t -f 'D:\360\clash\mihomo\config.test.yaml' -d 'D:\360\clash\mihomo'
   ```
   必须看到 `test is successful` 才可覆盖 `config.yaml`，随后热重载并切换策略组（`PUT http://127.0.0.1:9099/configs?force=true`），并恢复 `MihomoGuard` 与系统代理 `ProxyEnable=1`。

### 4.4 手机端交付与账本同步

1. 同步更新本机 `E:\antigravity\新加坡VPS代理修复\LOCAL_STATE.json` 与 `tmp\params.json`。
2. 同步生成新版手机配置：
   - **Shadowrocket / Streisand（最稳）**：更新 `out\iphone-vless-uri.txt`（`vless://<UUID>@<IP>:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=addons.mozilla.org&fp=chrome&pbk=<PUBLIC_KEY>&sid=<SHORT_ID>&type=tcp#%F0%9F%87%B8%F0%9F%87%AC%E6%96%B0%E5%8A%A0%E5%9D%A1-%E8%87%AA%E5%BB%BAVPS`）。
   - **sing-box 1.14+**：更新 `out\iphone-singbox.json`（核心避坑：`local` 用 `{ "type": "local", "tag": "local" }` 且 `dns.final: "local"` 避免国内 CDN 漏出海外；`route` 配 `default_network_strategy: "fallback"` 防 `pdp_ip0` 蜂窝网卡死；`quic -> reject` 必须放在国内 `direct` 规则之后；启用 `cache_file` 与 `strict_route: false`）。
3. 运行一键六项验证：
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File E:\antigravity\新加坡VPS代理修复\src\verify_proxy.ps1
   ```
   确认六项全过（统一口径）：出口 `country: SG`、`Google 200`、`Gemini 200`、`Claude 405/401`、**走代理查 `cip.cc` 仍返回真实国内 IP（非 VPS IP）且百度 `200`**、下载带宽最低可用线 **`≥ 1 MB/s`**（Vultr 普通直连白天约 `1.7～3.4 MB/s`，晚高峰可能降至 `~0.6 MB/s`；优化线路理想线 `≥ 5 MB/s`）。
