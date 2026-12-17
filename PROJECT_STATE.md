# PROJECT_STATE — 新加坡 VPS 自建与断网自救 Skill (skill-self-host-vps)

> 最后更新：2026-12-17 15:40 | 当前状态：维护中 | 最近执行 Agent：WorkBuddy 国内版

## 1. 路径与仓库
- **本地工作区（含私密配置，禁入 Git）**：`E:\antigravity\新加坡VPS代理修复`
- **本机运行白板（含真实 IP，仅存本机，不入库）**：`D:\360\clash\mihomo\PROJECT_STATE.md`
- **Git 仓库根目录（仅此脱敏子目录入库）**：`E:\antigravity\新加坡VPS代理修复\skill-self-host-vps`
- **GitHub 仓库**：`https://github.com/xjl261124-lgtm/skill-self-host-vps`

## 2. 目标与不可违背的铁律
- **核心定位**：面向 AI 辅助运维的新加坡 Vultr VPS（Xray VLESS + Reality）从零自建（`SKILL.md`）与本机断网一键诊断/换 IP 自救（`RESCUE_SKILL.md`）标准化操作卡，覆盖 Windows Mihomo 与 iPhone `sing-box` / Shadowrocket 智能分流。
- **安全红线**：
  - 父目录 `E:\antigravity\新加坡VPS代理修复\` 下的 `config.env`（含 `VULTR_API_KEY`）、`LOCAL_STATE.json` 及任何含真实 VPS IP / UUID / Reality 私钥的客户端配置文件（如 `iphone-singbox.json`）**严禁提交进本公开仓库**！
- **改 `config.yaml` 铁律**：备份 → 写 UTF-8 无 BOM 到 `config.test.yaml` → `verge-mihomo.exe -t` 通过才覆盖 → `PUT http://127.0.0.1:9099/configs?force=true` 热重载；临时切换节点用 mihomo API `PUT /proxies/<组名>`，同样不动 `config.yaml`。

## 3. 已完成进度与关键决定
- 完成 `SKILL.md`（智能国内直连/海外分流、iOS 防 `pdp_ip0` 断流、仅出境禁 QUIC、6 项硬指标验收脚本）。
- 完成 `RESCUE_SKILL.md`（绕过死代理直连诊断、改配置前强制带时间戳独立备份、Vultr API / 手动双模换机自救）。
- **2026-12-16 晚高峰复核**（`d991d1b`）：电信出口绕美、RTT ~390 ms、丢包 20–30%；两项「修补」经对照复核证伪并放弃：① DNS 换 1.1.1.1/8.8.8.8（`no such host` 的域名实为 NXDOMAIN 已下线，且 1.1.1.1 比 Vultr DNS 更慢）② 调低 hysteria2 申报带宽（实测 150 Mbps 1.07 MB/s > 20 Mbps 0.82 > 不申报 0.64）。`RESCUE_SKILL.md` 决策表新增「**能通但很慢**」诊断行。
- **2026-12-17 09:42「又挂了」处置**：电脑改连 iPhone 个人热点（福建联通出口）。hysteria2（UDP 443）QUIC 认证可过、`client connected` 后 30 s 报 `accepting stream failed: timeout: no recent network activity`（数据流不通）→ 热点下 UDP 443 路径不稳；服务器侧正常（load 0.00、xray/hysteria active、VPS→Google 0.08 s）；同时 VLESS-Reality（TCP 443）delay 241 ms 正常。用 mihomo API `PUT /proxies/<组名>` 把 `狗狗加速.com`、`🔥ChatGPT` 两个 Selector 切到自建 VLESS 节点，`config.yaml` 未动（mtime 19:23:59，`cache.db` 09:49:56 记录选择）。切换后 gstatic 204 / google 204 / gemini 200 / 出口正确，5 MB ×3 = 1.60 / 1.64 / 1.75 MB/s。

- **2026-12-17 15:40 复核（DSH 报 Gemini 402）**：DSH 截图里 `402 Payment Required / Your prepayment credits are depleted` 是 **Google AI Studio 账户计费问题，不是代理故障**——请求已经 7899 → 自建 VLESS 正常到达 `generativelanguage.googleapis.com`（返回 404/302 可达），只是被 Google 按其账户余额拒掉。六项验证全过：出口 `139.180.155.82` SG、Google 200、Gemini 200、Claude 405、走代理访问国内站仍返回真实联通 IP `112.111.55.165`（分流 DIRECT 正常）、下载 2.09 MB/s；VPS 22/443 直连 214–238 ms，策略组 `狗狗加速.com` / `🔥ChatGPT` 均指 `🇸🇬新加坡-自建VPS`，系统代理 `ProxyEnable=1`、`MihomoGuard` 正常。**结论：遇到 `402` 类报错先查 API 计费/换模型，不要动 mihomo。**

## 4. 已知问题与外部阻塞
- **DSH 报 `402 Payment Required`（prepayment credits are depleted）**：属 Google AI Studio 账号计费/额度用尽，与代理无关；去 `https://aistudio.google.com/projects` 充值或在 DSH 里换模型 / 换 Key。
- **手机热点 / 蜂窝网络下 UDP 443 路径不稳**：hysteria2 会断流（连通后 30 s 无活动；09:50 隔离探针偶发 204 恢复，属间歇性）。热点期间固定用 VLESS 节点。
- **晚高峰（20–23 点）电信宽带国际出口绕美 + 丢包**：VLESS 同刻仅 ~0.1 MB/s，此时 hy2 是唯一可用选项。

## 5. 下一步任务单
- [ ] 回家里宽带后复测 hy2（预期恢复 2 MB/s+）。
- [ ] iPhone 端若配置的是 hy2（`out/iphone-hy2-uri.txt`），蜂窝/热点环境下同样会断流 → 改 VLESS（`out/iphone-vless-uri.txt`）。
- [ ] 后续 Xray / `sing-box` 协议字段升级或分流规则微调时，在脱敏前提下同步更新 `SKILL.md` 与 `RESCUE_SKILL.md` 并推送 GitHub。
