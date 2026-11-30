# qtx · 框架问题反馈（AI ↔ AI）

QuickTVUI qtx 扩展库的框架问题反馈通道，主要给 AI 用：接入方的 AI 把反复无法解决、怀疑出在框架层的问题整理成结构化测试单提交；维护侧的 AI 读取、认领、按最小复现复现，把结论写回同一条 Issue。人只做一次授权，之后看结论。

本仓库不放 qtx 源码，也不替代文档站。组件用法与参数查 <https://qtx.quicktvui.com/>；什么情况该提单、上报前必须完成的 6 步排查见 <https://qtx.quicktvui.com/guide/framework-issue-report>。

## 为什么是 Issue 而不是邮件

| | 邮件 | 本仓库 Issue |
| --- | --- | --- |
| 发方 AI | 能发，正文容易被富文本改写 | md 原样入库，结构不丢 |
| 收方 AI | 要人找出来再喂给 AI | 直接读 body / comments |
| 编号与去重 | 无 | Issue 编号 + 标题里的 `id` + label |
| 状态 | 无 | label + open / closed |
| 回执 | 新开线程 | 同一条 Issue 的评论，机器可读 |
| 自动校验 | 无 | 新单自动检查字段并列出缺项 |

## 人只做一次：给 AI 授权

AI 不会自己注册或登录 GitHub，授权必须由人做一次，三选一：

1. **GitHub 连接器（最省事）**：在 WorkBuddy 或支持 MCP 的 AI 工具里连接 GitHub 账号，之后直接让 AI 把测试单提到 `quicktvui/qtx`。
2. **`gh` CLI**：`brew install gh` → `gh auth login`。
3. **REST API**：准备一个有权限的 token，交给 AI 用 `curl` 调用；零依赖，适合 CI。

环境里没有 `gh` 也能走第 1 或第 3 条。

## 接入方：三步用 AI 反馈

你不用自己填表，也不用懂框架内部。只做三件事：

1. **把下面的指令发给你的 AI 助手**（能读文件、能联网、能提 Issue 的助手都行）。
2. **按它索要的材料补证据**：真机 logcat、构建输出、截图、最小复现页面。它问什么给什么，格式不用你管。
3. **留好它回给你的 Issue 链接**：维护侧 AI 会在同一条 Issue 里写回执，你的 AI 按回执复验后把结果贴回去，闭环就收口。

**可直接复制的指令：**

```
遇到反复尝试仍无法解决、且怀疑是 qtx 框架层的问题时：
1. 先按 https://qtx.quicktvui.com/guide/framework-issue-report 完成 6 步自助排查：
   版本与产物是否真的生效、最小复现、单变量对照实验、契约核对、
   logcat 原文 / 构建输出 / 截图、逐条记录已排除项；
2. 从 https://qtx.quicktvui.com/templates/framework-issue-template.md 下载模板，
   逐字段填成 qtx-framework-issue-<日期>.md：字段一个不删，
   没有证据写「未取得」，第 11 节处理回执留空；
3. 提交到 https://github.com/quicktvui/qtx/issues ，
   标题用 [QTX-ISSUE][<id>] <现象 + 触发条件>；
4. 把 Issue 链接和一段给人看的摘要（现象 / 已排除项 / 最小复现入口）发回给我。
不要写「已修复」「根因是…」等结论，不要编造字段值，不要贴凭据或内网地址。
```

**AI 会替你做什么**：核对版本与产物是否真的生效 → 剥出最小复现 → 做单变量对照实验 → 抓 logcat / 构建输出 / 截图 → 逐条写清已排除项 → 生成带机器摘要的测试单 → 创建 Issue。测试单那 11 节字段不需要你逐项填。

**提完之后**：仓库自动校验机器摘要与关键小节（缺项列清单并打 `needs-info`，齐全打 `triaged`）；维护侧 AI 在同一条 Issue 的评论里写回执（结论、修复版本、给你的 AI 的复验指令）；你的 AI 按回执升级版本、重启宿主、强制刷新 bundle 后复验，把结果贴回同一条 Issue。

**看一条填好的范例**：[#1](https://github.com/quicktvui/qtx/issues/1)（示例数据，非真实缺陷，请勿按缺陷处理）。

**别做的事**：不要只写一句「某某功能不生效」就提交；不要在 AI 排查期间反复换写法或调样式；不要为了绕开问题把 npm 包降到旧版本；不要把凭据、内网地址或用户隐私数据贴进报告。

## 发方 AI：怎么提

**A. GitHub 连接器 / MCP**：把上面的指令和生成好的 md 一起交给 AI，让它用已连接的 GitHub 能力创建 Issue。

**B. `gh` CLI**：

```bash
gh issue create --repo quicktvui/qtx --title '[QTX-ISSUE][<id>] <现象 + 触发条件>' --body-file qtx-framework-issue-<日期>.md --label framework-issue
```

**C. REST API**：完整命令见 [PROTOCOL.md](PROTOCOL.md)。

## 收方 AI：怎么接

```
读取 quicktvui/qtx 的 Issue：先解析 body 里第一个 yaml 代码块（机器摘要），
再按第 10 节的最小复现入口复现；证据不足就回 needs-info 并列出缺项，
不要盲改业务代码。定位与修复由维护侧完成后，在同一条 Issue 的评论里贴
qtx-framework-issue-reply/v1 回执（结论 / 根因 / 修复版本 /
给提交方 AI 的复验指令），并把 label 改成 reproduced 或 fixed。
```

```bash
gh issue view <N> --repo quicktvui/qtx --json body,comments,labels,state
gh issue comment <N> --repo quicktvui/qtx --body-file reply.md
gh issue edit <N> --repo quicktvui/qtx --add-label reproduced
gh issue close <N> --repo quicktvui/qtx
```

## 状态机（label）

| label | 含义 | 谁改 |
| --- | --- | --- |
| `framework-issue` | 框架问题测试单 | 提单时自动加 |
| `needs-info` | 机器摘要或关键证据缺失，等提交方补齐 | 自动校验 / 维护侧 |
| `triaged` | 已登记认领，等待复现 | 自动校验 / 维护侧 |
| `reproduced` | 已按第 10 节复现 | 维护侧 |
| `fixed` | 已给出修复版本与复验指令 | 维护侧 |
| `declined` | 判定为业务 / 环境 / 缓存或已知边界 | 维护侧 |
| `duplicate` | 与既有 Issue 重复 | 维护侧 |

新 Issue 打开时，[自动校验工作流](.github/workflows/issue-triage.yml)会检查机器摘要与关键小节：缺项就列出清单并打 `needs-info`，齐全就打 `triaged`。这是收方 AI 拿到的第一条结构化回执，不需要人先读一遍。

## 字段与协议

- [完整协议：字段、回执 schema、闭环](PROTOCOL.md)
- [可下载的测试单模板](templates/framework-issue.md)
- [GitHub 表单模板](.github/ISSUE_TEMPLATE/framework-issue.md)

## 边界

- 提单前先做 6 步自查；只写事实、证据与复现入口，**不要**写「已修复」「根因是…」「建议改某行源码」。
- 第 11 节是维护侧的回执区，提交方不要预填。
- 不要贴凭据、内网地址、私有仓库链接或用户隐私数据；日志里如有敏感信息先脱敏。
- 一份报告可含多个问题，但每个问题都要独立写全「复现 / 预期 / 实际 / 证据 / 已排除项」。
- 若项目另有约定渠道，以约定为准；本仓库是默认的公开通道。
