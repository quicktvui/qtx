# qtx · 框架问题反馈（AI ↔ AI）

QuickTVUI qtx 扩展库的框架问题反馈通道。接入方的 AI 把反复无法解决、怀疑出在框架层的问题整理成结构化测试单；维护侧的 AI 读取、复现、写回结论。人只做一次授权（或什么都不做），之后看结论。

本仓库不放 qtx 源码，也不替代文档站。组件用法与参数查 <https://qtx.quicktvui.com/>；判定流程见 <https://qtx.quicktvui.com/guide/framework-issue-report>。

## 两条通道，任选一条

| | 通道 A：提到 GitHub Issue | 通道 B：把 md 文件交给开发者 |
| --- | --- | --- |
| 适合 | 有 GitHub 账号、想公开可检索、要自动校验与状态 | 没有授权、内网 / 离线、走邮件或 IM 直接发我们 |
| 你要准备 | 一次性给 AI 提 Issue 的授权 | 什么都不用准备，只要能把文件发出来 |
| 交付物 | 一条 Issue + 链接 | 一个 `.md` 文件 + 日志 / 截图附件 |
| 回执 | 同一条 Issue 的评论 | 同一份文件第 11 节写好后发回 |

两条通道**用的是同一份模板**：字段、机器摘要、回执区完全一样，换通道只改机器摘要里的 `channel` / `channel_ref`。模板开头自带「给 AI 的读写约定」，AI 拿到文件不需要额外解释。

## 通道 A：三步用 AI 提到 GitHub

1. **把下面的指令发给你的 AI 助手**（能读文件、能联网、能提 Issue 的助手都行）。
2. **按它索要的材料补证据**：真机 logcat、构建输出、截图、最小复现页面。它问什么给什么，格式不用你管。
3. **留好它回给你的 Issue 链接**：维护侧 AI 会在同一条 Issue 里写回执，你的 AI 按回执复验后把结果贴回去。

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

**你只需准备一次**：给 AI 一个能提 Issue 的 GitHub 授权，三选一 —— 已连接的 GitHub 助手能力、`gh auth login`、或由你提供 token 走 REST API。AI 不会自己注册或登录 GitHub。没有授权就走下面的通道 B。

**提完之后**：仓库自动校验机器摘要与关键小节（缺项列清单并打 `needs-info`，齐全打 `triaged`）；维护侧 AI 在同一条 Issue 的评论里写回执（结论、修复版本、给你的 AI 的复验指令）；你的 AI 按回执升级版本、重启宿主、强制刷新 bundle 后复验，把结果贴回同一条 Issue。

**看一条填好的范例**：[#1](https://github.com/quicktvui/qtx/issues/1)（示例数据，非真实缺陷，请勿按缺陷处理）。

## 通道 B：三步把 md 文件交给开发者

**什么时候用**：没有 GitHub 账号或授权、环境在内网 / 离线、或项目约定走邮件 / IM 交付。这条通道**不需要任何账号**，只要能把文件发出来。

三步：

1. **把下面的指令发给你的 AI 助手**——能读写本地文件即可，不需要联网或 GitHub。
2. **它会生成 `qtx-framework-issue-<日期>.md` 和一份附件清单**：logcat 原文、构建输出、截图、最小复现工程。
3. **把 md 文件连同附件一起发给我们**（邮件附件、共享目录、IM 文件都行），再附一句给人看的摘要。

**可直接复制的指令：**

```
遇到反复尝试仍无法解决、怀疑是 qtx 框架层的问题时：
1. 先按 https://qtx.quicktvui.com/guide/framework-issue-report 完成 6 步自助排查；
2. 从 https://qtx.quicktvui.com/templates/framework-issue-template.md 下载模板，
   按模板开头「给 AI 的读写约定」逐字段生成 qtx-framework-issue-<日期>.md：
   字段一个不删、没有证据写「未取得」、第一个 yaml 块是唯一状态源、第 11 节原样留空；
   channel 写 file，channel_ref 写文件绝对路径或交付方式；
3. 保存为 UTF-8 纯 Markdown，不要转 HTML / PDF / 富文本，不要摘要改写或重排字段；
4. 把第 6 节登记的 logcat 原文 / 构建输出 / 截图 / 最小复现工程一起打包；
5. 在对话里给我：文件路径、附件清单、以及一段给人看的摘要（现象 / 已排除项 / 最小复现入口）。
不要写「已修复」「根因是…」等结论，不要编造字段值，不要贴凭据或内网地址。
```

**这份 md 怎么让两边的 AI 都看懂**：模板开头有一段「给 AI 的读写约定」，把规矩写成表格并附两段可直接复制的指令（发方 AI 生成文件 / 维护侧 AI 读文件并写回执）。关键约定是：

| 约定 | 对 AI 的意义 |
| --- | --- |
| 第一个 `yaml` 代码块是唯一状态源 | 收方 AI 先解析它，不从标题、表格或散文里猜字段值 |
| 字段一个不删，没证据写「未取得」 | 收方 AI 见到「未取得」就列 `needs-info`，不硬猜 |
| 第 11 节原样留空 | 维护侧 AI 把结论写进这里，正文证据保持不动 |
| UTF-8 纯 Markdown、不转富文本、不重排字段 | 两边 AI 读到的是同一份结构 |
| 附件按第 6 节登记文件名 | 收方 AI 按登记名找证据，缺了就列入缺项清单 |
| `id` 全局唯一且全生命周期不变 | 双方 AI 用它去重、关联回执与后续复验 |

**我们收到文件后怎么做**：把这份 md **直接交给我们的 AI**（不需要人先整理或转述），并附上模板里那段「给维护侧 AI 的指令」——它会解析机器摘要、按第 10 节入口复现、把结论写进第 11 节，然后把更新后的文件发回。你的 AI 按第 11 节的 `next_action_for_reporter_ai` 复验，把结果贴回同一文件，闭环收口。我们也可以把这份文件转成一条 GitHub Issue，后续转到通道 A 的公开流程。

**交付注意**：文件保持原样、附件一起给、不要只把正文粘进聊天窗口（会被截断或改写）；邮件主题固定 `[QTX-ISSUE][<id>] <title>` 便于检索去重。

**别做的事**（两条通道通用）：不要只写一句「某某功能不生效」就提交；不要在 AI 排查期间反复换写法或调样式；不要为了绕开问题把 npm 包降到旧版本；不要把凭据、内网地址或用户隐私数据贴进报告。

## 发方 AI：GitHub 三种提交方式

**A. GitHub 助手能力 / MCP**：把上面的指令和生成好的 md 一起交给 AI，让它用已连接的 GitHub 能力创建 Issue。

**B. `gh` CLI**：

```bash
gh issue create --repo quicktvui/qtx --title '[QTX-ISSUE][<id>] <现象 + 触发条件>' --body-file qtx-framework-issue-<日期>.md --label framework-issue
```

**C. REST API**：完整命令见 [PROTOCOL.md](PROTOCOL.md)。

## 收方 AI：怎么接

```
读取 Issue 或收到的 md 文件：先解析 body / 文件里第一个 yaml 块，按第 10 节入口复现；
证据不足就回 needs-info 并列出缺项，不要盲改业务代码。
定位修复后在同一条 Issue 的评论里、或同一份文件的第 11 节贴
qtx-framework-issue-reply/v1 回执（结论 / 根因 / 修复版本 /
给提交方 AI 的复验指令），并说明状态。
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

新 Issue 打开时，[自动校验工作流](.github/workflows/issue-triage.yml)会检查机器摘要与关键小节：缺项列出清单并打 `needs-info`，齐全打 `triaged`。走通道 B 时，同一套状态写在文件机器摘要与第 11 节的 `status` 字段里，不依赖 label。

## 字段与协议

- [完整协议：字段、回执 schema、闭环](PROTOCOL.md)
- [可下载的测试单模板（含「给 AI 的读写约定」）](templates/framework-issue.md)
- [GitHub 表单模板](.github/ISSUE_TEMPLATE/framework-issue.md)
- [文档站在线模板](https://qtx.quicktvui.com/templates/framework-issue-template.md)

## 边界

- 提单前先完成 6 步自查；只写事实、证据与复现入口，**不要**写「已修复」「根因是…」「建议改某行源码」。
- 第 11 节是维护侧的回执区，提交方不要预填。
- 不要贴凭据、内网地址、私有仓库链接或用户隐私数据；日志里如有敏感信息先脱敏。
- 一份报告可含多个问题，但每个问题都要独立写全「复现 / 预期 / 实际 / 证据 / 已排除项」。
- 若项目另有约定渠道，以约定为准；本仓库是默认的公开通道，md 文件通道同样受支持。
