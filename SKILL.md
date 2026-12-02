# Skill · 自建新加坡 VPS 代理（Xray VLESS + Reality）

> 把这个文件整个交给 AI，说「按这个 skill 执行，先复述你的执行计划再动手」。
> 全程约 60 分钟，其中服务器操作 30 分钟，客户端接入 15 分钟，验证 15 分钟。

---

## 0. 这个 Skill 解决什么问题

用户长期依赖第三方机场（共享带宽 + 共享 IP），症状：
- 晚高峰带宽从 9 MB/s 掉到 0.38 MB/s（共享带宽被抢）
- 节点 IP 被其他用户用烂，触发 Google `429`、OpenAI/Anthropic 风控

自建一台**独享 IP + 独享带宽**的新加坡 VPS，成本约 `$6/月`，上述症状全部消失。

**为什么必须选新加坡机房**：用户的 Google / Anthropic / OpenAI 账号地区均为新加坡，出口国家不能变（跨地区跳变会触发账号风控）。**这是硬约束，不可为了速度改成日本或美国。**

---

## 1. 执行前必须向用户确认

**不要跳过这一步，信息不全就不要开始。**

| 项 | 说明 |
|---|---|
| VPS 的 IP、root 密码、SSH 端口 | 用户从 VPS 面板复制 |
| VPS 机房 | **必须是新加坡**。若是其他地区，先让用户重开 |
| 本地 mihomo 配置路径 | 本机一般在 `D:\360\clash\mihomo\config.yaml`，需确认 |
| 本地 mihomo 控制端口 | 一般 `127.0.0.1:9099`，需确认 |
| 现有分流规则是否要保留 | 默认**保留全部**，只新增节点，不改规则 |

---

## 2. 阶段一：采购 VPS

### 推荐商家（按性价比）

| 商家 | 新加坡价格 | 特点 |
|---|---|---|
| **Vultr** | $6/月（1vCPU/1GB/25GB/1TB） | 按小时计费，可随时销毁重建；免费换 IP 数次 |
| **DigitalOcean** | $6/月 | 界面友好，文档全 |
| **RackNerd** | ~$15/年 | 便宜但线路一般，晚高峰可能掉速 |

**买之前问客服或看评测**：新加坡是否走 CN2 / 三网优化；如果在国内访问 RTT > 200ms，考虑换商家。

### 规格要求

```
内存    1 GB 起（Xray 本身只占用 50MB 左右，1GB 足够）
流量    500 GB/月 起（个人日常 + YouTube 4K，1TB 更稳妥）
系统    Ubuntu 22.04 LTS 或 Debian 12（不要选 CentOS 7，太老）
```

### 采购后立刻验证（本地执行）

```bash
# 1. 能否 ping 通（部分商家禁 ping，不通不代表有问题）
ping -n 4 <VPS_IP>

# 2. 能否 SSH（Windows 用 PowerShell）
ssh -p <PORT> root@<VPS_IP>

# 3. 从 VPS 上测出口 IP 归属地
curl -s ipinfo.io | grep -E '"ip"|"country"|"city"'
# 期望：country 为 SG
```

**若 `country` 不是 SG**，立刻销毁重建 —— 商家偶尔会分配到错误机房。

---

## 3. 阶段二：服务器初始化

SSH 登录后按顺序执行。

### 3.1 更新系统 + 基础工具

```bash
apt update && apt upgrade -y
apt install -y curl wget unzip socat jq openssl
```

### 3.2 设置时区（便于看日志）

```bash
timedatectl set-timezone Asia/Shanghai
```

### 3.3 开启 BBR（拥塞控制，对带宽提升明显）

```bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
# 验证：输出应包含 bbr
sysctl net.ipv4.tcp_congestion_control
```

### 3.4 防火墙

**只开 SSH 端口和 443**，其他全关。

```bash
# 记下当前 SSH 端口（一般 22）
ss -tlnp | grep sshd

# 若装了 ufw
ufw allow <SSH端口>/tcp
ufw allow 443/tcp
ufw enable
ufw status
```

**注意**：先放行 SSH 端口再 `enable`，否则会把自己锁在外面。

### 3.5 关掉 IPv6（可选，但推荐）

避免 Google 看到 IPv6 出口导致与账号地区不一致。

```bash
sysctl -w net.ipv6.conf.all.disable_ipv6=1
sysctl -w net.ipv6.conf.default.disable_ipv6=1
echo "net.ipv6.conf.all.disable_ipv6=1" >> /etc/sysctl.conf
echo "net.ipv6.conf.default.disable_ipv6=1" >> /etc/sysctl.conf
```

---

## 4. 阶段三：部署 Xray + Reality

### 4.1 安装 Xray

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
# 验证
xray version
```

**若 GitHub 拉取失败**：先用 `curl -s ipinfo.io` 确认服务器能访问外网；仍失败则改用镜像源或手动上传二进制。

### 4.2 生成参数

```bash
# ① UUID（客户端身份标识）
cat /proc/sys/kernel/random/uuid
# 例：a1b2c3d4-e5f6-7890-abcd-ef1234567890

# ② x25519 密钥对（Reality 必需）
xray x25519
# 输出形如：
#   Private key: xxxxxxxx
#   Public key:  yyyyyyyy
# 【重要】Private key 填服务器配置，Public key 填客户端配置

# ③ ShortId（8 位十六进制）
openssl rand -hex 8
# 例：1a2b3c4d5e6f7a8b
```

**把这三个值记下来，后面服务器和客户端都要用。**

### 4.3 选择伪装目标（dest）

`dest` 是 Reality 用来伪装 TLS 握手的真实网站，要求：
- 支持 TLS 1.3
- 不是 Cloudflare 中转（否则握手特征异常）
- 与 VPS 地理位置接近（延迟自然）

**推荐**：

| dest | serverName | 说明 |
|---|---|---|
| `www.microsoft.com:443` | `www.microsoft.com` | 微软自家 CDN，全球节点多 |
| `www.apple.com:443` | `www.apple.com` | 稳定 |
| `www.lovelive-anime.jp:443` | 同左 | 社区常用，但需测试可用性 |

**验证 dest 可用**：

```bash
curl -I --tlsv1.3 https://www.microsoft.com
# 期望：HTTP/2 200
```

### 4.4 写服务器配置

编辑 `/usr/local/etc/xray/config.json`，**整段替换**：

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "listen": "0.0.0.0",
      "port": 443,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "在这里填UUID",
            "flow": "xtls-rprx-vision"
          }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "dest": "www.microsoft.com:443",
          "xver": 0,
          "serverNames": ["www.microsoft.com"],
          "privateKey": "在这里填Private key",
          "shortIds": ["在这里填ShortId"]
        }
      },
      "sniffing": {
        "enabled": true,
        "destOverride": ["http", "tls", "quic"]
      }
    }
  ],
  "outbounds": [
    { "protocol": "freedom", "tag": "direct" },
    { "protocol": "blackhole", "tag": "block" }
  ]
}
```

### 4.5 启动并验证

```bash
# 语法检查
xray run -test -config /usr/local/etc/xray/config.json

# 启动
systemctl restart xray
systemctl enable xray

# 状态
systemctl status xray --no-pager

# 端口监听
ss -tlnp | grep 443
```

**若 `status` 是 `failed`**，看日志：

```bash
journalctl -u xray -n 50 --no-pager
```

常见原因：JSON 语法错误、私钥填错、端口被占用。

---

## 5. 阶段四：接入本地 mihomo

### 5.1 在 proxies 列表里新增节点

打开本地 mihomo 配置（默认 `D:\360\clash\mihomo\config.yaml`），在 `proxies:` 下追加：

```yaml
  - name: "🇸🇬自建VPS"
    type: vless
    server: <VPS_IP>
    port: 443
    uuid: <UUID>
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.microsoft.com
    reality-opts:
      public-key: <Public key>
      short-id: <ShortId>
    client-fingerprint: chrome
```

**注意缩进**：`- name:` 前是 2 个空格，其余字段 4 个空格，与现有节点保持一致。

### 5.2 加入策略组

在 `proxy-groups` 里找到 `🔥ChatGPT` 组，把新节点名加进 `proxies:` 列表：

```yaml
  - name: 🔥ChatGPT
    type: select
    proxies:
      - 🇸🇬自建VPS        # ← 新增，放第一位
      - 🇸🇬15新加坡-全网优化(hy2)
      - ...其余原有节点
```

### 5.3 重启 mihomo

```powershell
# Windows
Stop-Process -Name verge-mihomo -Force -ErrorAction SilentlyContinue
Start-Sleep 2
Start-Process -FilePath 'D:\360\clash\Clash Verge\verge-mihomo.exe' -ArgumentList '-d','D:\360\clash\mihomo' -WindowStyle Hidden
```

**若配置有语法错误，内核会启动失败**，看 `D:\360\clash\mihomo\` 下的日志，或直接命令行前台运行看报错：

```powershell
& 'D:\360\clash\Clash Verge\verge-mihomo.exe' -d 'D:\360\clash\mihomo' -f config.yaml
```

---

## 6. 阶段五：验证清单

**六项全过才算成功，任何一项不过都要回去排查。**

| # | 检查项 | 命令 | 期望 |
|---|---|---|---|
| 1 | 出口国家 | `curl.exe -x http://127.0.0.1:7899 https://ipinfo.io/json` | `country: SG` |
| 2 | 出口 IP 是 VPS 的 | 同上 | `ip` 等于 VPS IP |
| 3 | Google 能访问 | `curl.exe -x http://127.0.0.1:7899 -w "%{http_code}" -L https://www.google.com/` | `200`（**不是 429**） |
| 4 | Anthropic API | `curl.exe -x http://127.0.0.1:7899 -w "%{http_code}" https://api.anthropic.com/v1/messages` | `405` 或 `401` |
| 5 | 下载带宽 | `curl.exe -x http://127.0.0.1:7899 -o NUL -w "%{speed_download}" "https://speed.cloudflare.com/__down?bytes=10000000"` | **≥ 5 MB/s** |
| 6 | 分流未破坏 | `curl.exe --max-time 8 http://cip.cc`（不走代理） | 显示本机真实国内 IP |

**第 6 项特别重要**：加节点时容易改坏 `rules` 段，导致国内网站也走代理。

---

## 7. 故障排查

| 症状 | 可能原因 | 处理 |
|---|---|---|
| SSH 连不上 | 防火墙拦了 / 密码错 / 商家还没开机 | 面板里看开机状态；用 VNC 控制台进去关 ufw |
| `xray status` failed | JSON 语法 / 私钥填错 / 443 被占 | `journalctl -u xray -n 50` 看具体报错 |
| 客户端连不上，日志显示 `handshake failed` | UUID / Public key / shortId 填错 | 四个值逐一核对，尤其私钥和公钥不能填反 |
| 连上了但访问不了网站 | `dest` 伪装目标不可用 | 换 `www.apple.com:443` 重试 |
| 能上网但很慢 | 线路差 / 没开 BBR | 确认 BBR 已开；换商家或换机房 |
| Google 返回 429 | 新 IP 也被标记（少见） | 换 IP（Vultr 支持免费换）或等 24 小时 |
| 国内网站也走代理了 | `rules` 段被改坏 | 对比备份的 `config.yaml.bak`，恢复 `GEOSITE,cn,DIRECT` 等规则 |

---

## 8. 安全边界（执行时必须遵守）

**这些是硬约束，不是建议。**

1. **只给用户一个人用。** 不得添加第二个 UUID、不得分享给家人朋友、不得合租分摊成本。
   - 一旦「给别人用」成立，性质从行政违法跳到刑事（非法经营罪，刑法第 225 条）。
2. **不在服务器上存放任何文件**，不做其他人的中转，不挂任何对外服务。
3. **不搭建任何用于传播内容的服务**（论坛、图床、代理池）。
4. **VPS 商的服务条款另算**：多数商家禁止「给第三方转发」，违反的后果是封号（合同问题，非法律问题）。个人自用一般不会触发。

---

## 9. 成本与维护

| 项 | 金额 / 频率 |
|---|---|
| VPS | $6/月 ≈ ¥43 |
| 流量 | **实际用量 200 GB/月足够**（4K 每小时 7 GB，200 GB ≈ 28 小时 4K；1080p 每小时 1.5 GB，≈130 小时）。但 $6 档 VPS 起步就是 500 GB～1 TB，不用为流量加钱 |
| 维护 | 几乎为零；内核会随系统更新 |
| IP 被墙 | 换 IP（Vultr 免费数次），或销毁重建 |

**流量选型结论**：买最便宜的 $6 档（通常 1 TB）即可，200 GB 的用量对 AI 对话 + 视频娱乐完全够，不用担心超额。

### 日常运维三条命令

```bash
# 看状态
systemctl status xray --no-pager

# 看最近日志
journalctl -u xray -n 30 --no-pager

# 重启
systemctl restart xray
```

### 证书/密钥轮换（可选，每半年）

Reality 不需要证书，但建议定期换 `shortIds`：

```bash
openssl rand -hex 8   # 生成新 shortId
# 同时改服务器 config.json 和客户端 mihomo 配置
systemctl restart xray
```

---

## 10. 完成后交付给用户的信息

执行完毕后，把这几项整理成一份清单交给用户：

```
VPS IP          :
SSH 端口        :
系统            :
Xray 版本       :
UUID            :
Public key      :
ShortId         :
dest / serverName :
本地节点名      :
月成本          :
验证结果（6 项）:
备份文件路径    :
```

**同时提醒用户**：`config.yaml` 改动前必须备份，本地已有 `.bak` 系列文件，不要覆盖。

### 10.1 【强制】必须交付三份「可直接粘贴」的成品

**不要让用户自己找占位符替换。** 执行者必须用实际生成的参数，把下面三份内容**填好了再交给用户**，用户只做复制粘贴。

---

#### 成品 ①：iPhone sing-box 配置（整段 JSON，用户粘进 App 就完事）

把附录 B.3 模板里的 `VPS_IP` / `UUID` / `PUBLIC_KEY` / `SHORT_ID` 全部替换成实际值，输出**完整可用的 JSON**，并在前面标注：

> 打开 sing-box → 配置 → 新建 → 粘贴以下内容 → 保存 → 启用 → 允许添加 VPN 配置

替换对照：

| 占位符 | 取自 |
|---|---|
| `VPS_IP` | 第 1 节确认的 VPS IP |
| `UUID` | 4.2 生成的 UUID |
| `PUBLIC_KEY` | 4.2 生成的 x25519 **公钥**（不是私钥） |
| `SHORT_ID` | 4.2 生成的 ShortId |

---

#### 成品 ②：电脑 mihomo 节点块（粘贴进 `proxies:` 下）

同样填好实际值，输出可直接粘贴的 YAML：

```yaml
  - name: "🇸🇬自建VPS"
    type: vless
    server: <实际IP>
    port: 443
    uuid: <实际UUID>
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: www.microsoft.com
    reality-opts:
      public-key: <实际公钥>
      short-id: <实际ShortId>
    client-fingerprint: chrome
```

**并说明插入位置**：`config.yaml` 的 `proxies:` 列表末尾，缩进 2 空格，与现有节点同级。

---

#### 成品 ③：一键验证脚本（用户复制到 PowerShell 直接跑）

生成一段把六项检查串起来的命令，用户粘贴执行就能看到全绿/全红：

```powershell
# 自建节点验证 · 六项
$p = 'http://127.0.0.1:7899'
Write-Host "1) 出口国家" -ForegroundColor Cyan
(curl.exe -s --max-time 15 -x $p https://ipinfo.io/json | ConvertFrom-Json) | Select-Object ip,country,org
Write-Host "2) Google 可达" -ForegroundColor Cyan
curl.exe -s -o NUL --max-time 20 -x $p -w "  google: %{http_code}`n" -L https://www.google.com/
Write-Host "3) Claude API" -ForegroundColor Cyan
curl.exe -s -o NUL --max-time 20 -x $p -w "  anthropic: %{http_code}`n" https://api.anthropic.com/v1/messages
Write-Host "4) Gemini API" -ForegroundColor Cyan
curl.exe -s -o NUL --max-time 20 -x $p -w "  gemini: %{http_code}`n" https://generativelanguage.googleapis.com/v1beta/models
Write-Host "5) 下载带宽" -ForegroundColor Cyan
$s = curl.exe -s -o NUL --max-time 30 -x $p -w "%{speed_download}" "https://speed.cloudflare.com/__down?bytes=10000000"
Write-Host "  $([math]::Round([double]$s/1MB,2)) MB/s"
Write-Host "6) 国内分流未坏（不走代理）" -ForegroundColor Cyan
curl.exe -s --max-time 8 http://cip.cc | Select-Object -First 4
```

**判定标准**：1 是 `SG`、2 是 `200`、3 是 `405/401`、4 是 `403`、5 ≥ `5 MB/s`、6 显示真实国内 IP。

---

#### 成品 ④（可选）：iPhone 上的分流说明

告诉用户 sing-box 那段 JSON 已经内置了 `geosite:cn / geoip:cn → direct`，**国内 App 自动直连，不需要额外配置**。

---

---

## 附：与现有环境的衔接

用户本机已有 mihomo（Clash Verge Rev 内核）在跑，具备：

- 系统代理 `127.0.0.1:7899`
- 控制端口 `127.0.0.1:9099`
- 三层分流（国内直连 / AI 走代理 / Google 系走代理）
- 看门狗（计划任务 `MihomoGuard`，每分钟检查，崩溃自愈）
- 测速脚本 `D:\360\clash\mihomo\speedtest.ps1`（**已锁定只在新加坡节点间切换**）

**本 skill 只做「加节点」，不动以上任何机制。**

接入后，`speedtest.ps1` 会自动把新节点纳入候选（因为节点名含「新加坡」），无需改脚本。若希望它优先选自建节点，把节点名改成含「新加坡」字样即可。

---

## 附录 B：iPhone / 移动端接入

电脑配好之后，手机需要单独装客户端。**电脑和手机共用同一个 UUID**，不需要在服务器上额外配置。

### B.1 客户端选择

| 客户端 | 价格 | Reality | 备注 |
|---|---|---|---|
| **sing-box** | 免费 | ✅ | 官方 App Store 有，但需外区账号 |
| **Shadowrocket（小火箭）** | ¥18 买断 | ✅ | 最主流，配置最直观 |
| Stash | ¥50+/年 | ✅ | 功能强，规则细 |
| Loon | ¥60+ | ✅ | 偏进阶 |

**关键前提：中国区 App Store 已全部下架这些客户端。** 必须有**外区 Apple ID**（美区 / 新加坡区 / 港区）才能下载。

### B.2 没有外区 Apple ID 时的三个选择

1. **注册一个**：地址填外区、付款方式选「无」，部分客户端（如 sing-box）免费下载不需要付款方式
2. **继续用机场的 App**：狗狗加速这类机场自带客户端，自建节点只在电脑上用
3. **TestFlight**：部分客户端偶尔开放测试名额，不稳定

**最实际的是第 1 条** —— sing-box 免费，注册外区 ID 后直接下载，不涉及付款。

### B.3 sing-box 配置（免费方案，推荐）

> **执行者注意：这一节只是模板。**
> 交付时必须按 **第 10.1 节「成品 ①」** 的要求，把 4 个占位符替换成真实参数，输出一份**完整可粘贴的 JSON**。
> **不要把带占位符的模板原样丢给用户。**

App 内新建配置，粘贴下面这段（替换 4 个占位符）。

**这套配置是「白名单模式」**：

| 行为 | 说明 |
|---|---|
| **默认** | `final: "direct"` —— **全部直连**，不经过代理 |
| **只有列出的域名** | 走代理（OpenAI / Anthropic / Google / YouTube / GitHub / xAI / Antigravity） |
| **微信、淘宝、B站、银行 App** | **完全不经过代理**，速度和不开 VPN 一样 |
| 遇到没列出的国外站打不开 | 把域名加进 `route.rules` 的某个 `domain_suffix` 数组里 |

**注意**：`domain_suffix: ["google.com"]` 会自动匹配所有子域（`gemini.google.com`、`mail.google.com` 等），不需要逐个列出。

```json
{
  "log": { "level": "warn" },

  "dns": {
    "servers": [
      { "tag": "remote", "address": "https://1.1.1.1/dns-query", "detour": "vps" },
      { "tag": "local",  "address": "223.5.5.5", "detour": "direct" }
    ],
    "rules": [
      { "domain_suffix": [
          "google.com", "googleapis.com", "googleusercontent.com", "gstatic.com", "gvt1.com",
          "youtube.com", "googlevideo.com", "ytimg.com",
          "openai.com", "chatgpt.com", "oaistatic.com", "oaiusercontent.com",
          "anthropic.com", "claude.ai",
          "github.com", "githubusercontent.com", "githubassets.com",
          "x.ai", "x.com", "grok.com",
          "antigravity.google", "openrouter.ai"
      ], "server": "remote" }
    ],
    "final": "local"
  },

  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "inet4_address": "172.19.0.1/30",
      "auto_route": true,
      "strict_route": true,
      "sniff": true
    }
  ],

  "outbounds": [
    {
      "type": "vless",
      "tag": "vps",
      "server": "VPS_IP",
      "server_port": 443,
      "uuid": "UUID",
      "flow": "xtls-rprx-vision",
      "tls": {
        "enabled": true,
        "server_name": "www.microsoft.com",
        "utls": { "enabled": true, "fingerprint": "chrome" },
        "reality": {
          "enabled": true,
          "public_key": "PUBLIC_KEY",
          "short_id": "SHORT_ID"
        }
      }
    },
    { "type": "direct", "tag": "direct" }
  ],

  "route": {
    "rules": [
      { "domain_suffix": ["openai.com", "chatgpt.com", "oaistatic.com", "oaiusercontent.com"], "outbound": "vps" },
      { "domain_suffix": ["anthropic.com", "claude.ai", "claude.com"], "outbound": "vps" },
      { "domain_suffix": ["google.com", "googleapis.com", "gstatic.com", "googleusercontent.com", "ggpht.com", "gvt1.com", "gvt2.com"], "outbound": "vps" },
      { "domain_suffix": ["youtube.com", "youtu.be", "ytimg.com", "googlevideo.com"], "outbound": "vps" },
      { "domain_suffix": ["antigravity.google", "openrouter.ai"], "outbound": "vps" },
      { "domain_suffix": ["github.com", "githubusercontent.com", "githubassets.com"], "outbound": "vps" },
      { "domain_suffix": ["x.ai", "grok.com", "x.com", "twitter.com"], "outbound": "vps" }
    ],
    "final": "direct",
    "auto_detect_interface": true
  }
}
```

保存 → 启用 → 首次会弹「添加 VPN 配置」，允许即可。

**上面这段已经内置了国内直连规则**（geosite:cn / geoip:cn → direct），不用额外配。

### B.4 Shadowrocket 配置（付费方案）

右上角 `+` → 类型选 **VLESS**，逐项填：

```
地址        VPS_IP
端口        443
UUID        你的 UUID
传输        tcp
TLS         开
Reality     开
ServerName  www.microsoft.com
PublicKey   你的 Public key
ShortId     你的 ShortId
Flow        xtls-rprx-vision
```

保存后选中节点 → 全局路由选「配置」（自己写规则）或直接用默认。

### B.5 手机上的注意事项

| 项 | 说明 |
|---|---|
| **UUID 共用** | 手机和电脑用同一个，不用在服务器端加第二个 |
| **同时在线的连接数** | Xray 默认不限，自己两三台设备完全没问题 |
| **VPN 图标常驻** | iOS 正常现象，不代表在跑流量 |
| **电量** | 分流正确的话（国内直连）耗电和平时差别不大 |
| **5G / WiFi 切换** | 会自动重连，偶尔需要手动关开一次 VPN |

### B.6 手机端不能做的事

**不要把这个节点分享给别人。** 手机上「分享配置」「导出节点」这类功能都不要用 —— 一旦分享出去，就变成「给他人提供」的行为，性质从行政违法跳到刑事（刑法第 225 条）。

**只在自己的设备之间使用**（电脑 + 手机 + 平板），这是安全的。
