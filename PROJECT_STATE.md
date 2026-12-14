# PROJECT_STATE — 新加坡 VPS 自建与断网自救 Skill (skill-self-host-vps)

> 最后更新：2026-12-14 | 当前状态：维护中 | 最近执行 Agent：Antigravity

## 1. 路径与仓库
- **本地工作区（含私密配置，禁入 Git）**：`E:\antigravity\新加坡VPS代理修复`
- **Git 仓库根目录（仅此脱敏子目录入库）**：`E:\antigravity\新加坡VPS代理修复\skill-self-host-vps`
- **GitHub 仓库**：`https://github.com/xjl261124-lgtm/skill-self-host-vps`

## 2. 目标与不可违背的铁律
- **核心定位**：面向 AI 辅助运维的新加坡 Vultr VPS（Xray VLESS + Reality）从零自建（`SKILL.md`）与本机断网一键诊断/换 IP 自救（`RESCUE_SKILL.md`）标准化操作卡，覆盖 Windows Mihomo 与 iPhone `sing-box` / Shadowrocket 智能分流。
- **安全红线**：
  - 父目录 `E:\antigravity\新加坡VPS代理修复\` 下的 `config.env`（含 `VULTR_API_KEY`）、`LOCAL_STATE.json` 及任何含真实 VPS IP / UUID / Reality 私钥的客户端配置文件（如 `iphone-singbox.json`）**严禁提交进本公开仓库**！

## 3. 已完成进度与关键决定
- 完成 `SKILL.md`（智能国内直连/海外分流、iOS 防 `pdp_ip0` 断流、仅出境禁 QUIC、6 项硬指标验收脚本）。
- 完成 `RESCUE_SKILL.md`（绕过死代理直连诊断、改配置前强制带时间戳独立备份、Vultr API / 手动双模换机自救）。

## 4. 已知问题与外部阻塞
- 暂无（现行节点与急救流程已稳定运行）。

## 5. 下一步任务单
- [ ] 后续 Xray / `sing-box` 协议字段升级或分流规则微调时，在脱敏前提下同步更新 `SKILL.md` 与 `RESCUE_SKILL.md` 并推送 GitHub。
