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
| 流量 | 1 TB/月（YouTube 4K 约 7GB/小时，够 140 小时） |
| 维护 | 几乎为零；内核会随系统更新 |
| IP 被墙 | 换 IP（Vultr 免费数次），或销毁重建 |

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
