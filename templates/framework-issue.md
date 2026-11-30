# QTX 框架问题测试单

> 由 AI 在完成自助排查、确认「疑似框架层问题」后填写。
> **这份 md 是协议，不是邮件正文，也不是给人读的说明文**：它既是发方 AI 的输出，也是收方 AI 的输入。
> 两条交付通道任选：提到 <https://github.com/quicktvui/qtx/issues>，或**把这份 md 文件连同证据一起交给开发者**。换通道不改文件格式。
> **接入方不需要自己填这 11 节**——把[反馈页第 0 节的指令](https://qtx.quicktvui.com/guide/framework-issue-report)交给 AI 助手即可。
> 只写可复现的事实与证据；没有证据的字段写「未取得」，不要删除字段。
> 不要写「已修复」「根因是…」「建议改某行源码」等越权结论；第 11 节由接收方 AI 或维护者填写，提交方不要预填。

## 给 AI 的读写约定（本文件自描述，勿删）

这份 md 是**机器之间交接的协议文件**。生成、解析、回写都按下面几条执行，任何一方 AI 拿到文件都能直接开工：

| 约定 | 发方 AI 生成时 | 收方 AI 读取 / 回写时 |
| --- | --- | --- |
| 唯一状态源 | 第一个 `yaml` 代码块填全部机器摘要字段，一个不删 | 先解析这个块，再读正文；不要从标题、表格或散文里猜字段值 |
| 缺证据 | 写「未取得」，不要留空、不要删字段、不要编造 | 看到「未取得」就列入 `needs-info`，不要据此下结论 |
| 回执区 | 第 11 节原样留空，不要预填 | 结论写进第 11 节的 `yaml` 与表格，正文证据保持不动 |
| 格式 | UTF-8 纯 Markdown；不要转 HTML / 富文本 / PDF，不要摘要改写、不要重排字段 | 直接读原文，不要用「总结」替代字段 |
| 命名与 `id` | `qtx-framework-issue-<日期>.md`；`id` 全局唯一、全生命周期不变 | 用 `id` 去重、关联回执与后续复验 |
| 附件 | logcat / 构建输出 / 截图按第 6 节登记文件名，与 md 一起交付 | 按登记名找附件，缺附件列入 `needs-info` |

**给发方 AI 的指令（生成文件用，可直接复制）**：

```
按 https://qtx.quicktvui.com/templates/framework-issue-template.md 生成一份 qtx-framework-issue-<日期>.md：
1. 完成 6 步排查后逐字段填写，字段一个不删，没有证据写「未取得」；
2. 第一个 yaml 块填 schema / id / title / created_at / status / reporter / channel / channel_ref / environment / doc_refs / evidence；
3. channel 写 file；channel_ref 写文件的绝对路径或交付方式（邮件附件 / 共享目录 / 直接发给开发者）；
4. 第 11 节原样留空；
5. 保存为 UTF-8 纯 Markdown，连同第 6 节登记的日志 / 截图一起交给开发者；
6. 在对话里给一段给人看的摘要（现象 / 已排除项 / 最小复现入口 / 文件路径）。
不要写「已修复」「根因是…」等结论，不要编造字段值，不要把文件转成富文本或摘要。
```

**给维护侧 AI 的指令（读文件 + 写回执用，可直接复制）**：

```
读取这份 md：先解析第一个 yaml 块拿到 id / 环境 / 状态 / 证据，再按第 10 节的入口复现。
证据不足就在第 11 节回执里写 needs-info 并列出缺项，不要盲改业务代码。
定位完成后把结论写入第 11 节的 yaml 与表格（status / root_cause / fix_version /
verification / next_action_for_reporter_ai），正文证据保持原样；
把更新后的文件回传给提交方 AI，它按 next_action_for_reporter_ai 复验后把结果贴回同一文件。
```

## 0. 提交信息

**机器可读摘要（AI 必填）**：文件里第一个 `yaml` 代码块是唯一状态源，接收方 AI 先读这里再读正文。字段值用双引号包裹，布尔值不要加引号。

```yaml
schema: qtx-framework-issue/v1
id: "qtx-issue-<YYYYMMDD>-<短标识>"
title: "<一句话：现象 + 触发条件>"
created_at: "<YYYY-MM-DD HH:mm>"
status: "open"                 # open | triaged | needs-info | reproduced | fixed | declined | duplicate
reporter: "<项目名 / 提交方标识>"
channel: "<github-issue | file | email | shared-path>"   # 本次实际投递通道；file = 生成 md 文件交给开发者
channel_ref: "<邮件主题 / 共享路径 / Issue 编号；未约定写「未指定」>"
environment:
  npm_package: "@quicktvui/qtx@<version>"
  runtime_component: "<versionCode / md5 / 装载证据>"
  plugin: "<版本或 md5；未使用写「未使用」>"
  device: "<机型 / Android 版本 / 分辨率>"
  host: "<宿主标识 / 启动 URI / bundle 托管方式>"
doc_refs:
  - "<本次读过的文档站 URL>"
evidence:
  logcat: false
  build_output: false
  screenshots: false
```

| 项 | 值 |
| --- | --- |
| 提交时间 | `<YYYY-MM-DD HH:mm>` |
| 提交方 / 项目 | `<项目名与联系人>` |
| npm 包版本 | `@quicktvui/qtx@<version>` |
| 运行时组件版本 | `<versionCode / md5 / 装载证据>` |
| 设备与系统 | `<机型、Android 版本、分辨率>` |
| 宿主与加载方式 | `<宿主标识、启动 URI、bundle 托管方式>` |
| 文档依据 | `<本次读过的文档站 URL，逐条列出>` |

## 1. 问题标题

`<一句话：现象 + 触发条件>`

## 2. 复现步骤

1. `<可执行的步骤，含命令 / URI / 入口>`
2. `<…>`
3. `<…>`

## 3. 最小复现代码

```vue
<!-- 剥掉业务代码后仍可触发问题的最小页面 -->
```

或最小数据：

```ts
// <最小 rows / props / 配置>
```

## 4. 预期与实际

| | 内容 |
| --- | --- |
| 预期 | `<按文档契约应当出现的可观察结果>` |
| 实际 | `<真机上实际出现的可观察结果>` |

## 5. 对照实验

| 变量 | 设置 A | 设置 B | 结果差异 |
| --- | --- | --- | --- |
| `<一次只改一个变量>` | `<值>` | `<值>` | `<差异>` |

## 6. 运行时证据

- logcat 关键行（**原文，不改写、不概括**）：

```
<粘贴原文>
```

- 构建输出：

```
<粘贴原文>
```

- 截图：`<文件路径 / 链接>` —— 画面描述：`<看得到什么、看不到什么>`

## 7. 已排除项

- [ ] 版本不一致：`<怎么核对的、结论>`
- [ ] 宿主未重启 / bundle 缓存：`<怎么确认画面确实刷新了、结论>`
- [ ] 用法与平台约束不符：`<对照了哪条契约、结论>`
- [ ] 业务代码干扰：`<是否已做最小复现、结论>`
- [ ] 文档已写明的已知边界：`<查过哪些页、结论>`

## 8. 判定依据

`<为什么倾向框架层而不是业务 / 环境 / 平台侧；引用哪条文档契约或对照实验结果>`

## 9. 影响范围与临时规避

- 影响：`<哪些页面 / 组件 / 场景受影响>`
- 临时规避：`<当前是否绕过、怎么绕过；没有就写「无」>`

## 10. 建议维护者复验的入口

`<维护者照着做即可复现的命令 / 页面 / 数据 / 验证页入口>`

## 11. 处理回执（接收方 AI / 维护者追加；提交方不要删、不要预填）

**机器可读回执**：处理过程中只改这一段的状态与结论，正文证据保持原样，便于双方 AI 对比。

```yaml
schema: qtx-framework-issue-reply/v1
issue_id: "<与第 0 节 id 一致>"
status: "triaged"              # triaged | needs-info | reproduced | fixed | declined | duplicate
claimed_by: "<接收方标识>"
claimed_at: "<YYYY-MM-DD HH:mm>"
root_cause: "<未定位写「未定位」>"
fix_version: "<修复版本 / 提交；未修复写「无」>"
verification: "<维护侧复验结论>"
next_action_for_reporter_ai: "<给提交方 AI 的复验指令>"
```

| 项 | 内容 |
| --- | --- |
| 认领与判定 | `<谁在什么时间认领；是否确认为框架层问题>` |
| 复现结果 | `<按第 10 节能否复现；不能复现时指出缺哪一项证据>` |
| 定位结论 | `<根因与证据；未定位写「未定位」>` |
| 修复与影响版本 | `<修复版本 / 提交 / 受影响版本范围；未修复写「无」>` |
| 给提交方 AI 的复验指令 | `<升级到的版本、重启宿主进程、useLatest=true 强制刷新、最小复现入口、判定通过的可见变化>` |
| 回执通道 | `<原邮件回复 / 原文件回写 / Issue 评论；与第 0 节 channel 保持一致>` |

---

## 投递与闭环（通道可换，格式不变）

**一、协议层（唯一必选）**：保存为 `qtx-framework-issue-<日期>.md`，`id` 全局唯一、且在同一问题的整个生命周期内不变。机器摘要里的 `status` / `channel` / `channel_ref` 用于枚举、认领与去重。换通道不改动文件里的任何字段。

**二、通道层（任选一个）**

| 通道 | 发方 AI 直接投递 | 收方 AI 直接读取与回写 | 状态 / 去重 | 适用时点 |
| --- | --- | --- | --- | --- |
| **md 文件交付** | 生成 `qtx-framework-issue-<日期>.md` 与附件，直接交给开发者 | 直接读这份 md，把第 11 节回写进同一文件再发回 | 文件内 `id` + `status` | 没有 GitHub 授权 / 内网 / 邮件或 IM 交付；**最通用** |
| GitHub Issue | 可以：`gh issue create --body-file <本文件>`，或 REST API / 已授权的 GitHub 助手能力 | 可以：读正文与评论、评论写回执、label 改状态 | Issue 编号 + label + state | 默认公开通道 |
| 共享目录 / 云文档 | 可以：写入文件并更新索引 | 可以：扫索引、认领、把第 11 节回写进同一文件 | 文件内 `status` + 索引 | 内部团队，人工搬运最少 |
| 邮箱 | 可以：md 作正文原样粘贴或作附件，AI 可直接发信 | 需要人把邮件找出来再交给 AI；邮件里无法回写 | 无 | 只能发邮件时的兜底 |

**三、通道 B：把 md 文件交给开发者**（无需任何账号或授权）

1. 发方 AI 按[反馈页第 0 节](https://qtx.quicktvui.com/guide/framework-issue-report)的指令生成 md 文件；机器摘要里 `channel` 写 `file`，`channel_ref` 写文件绝对路径或交付方式。
2. 文件保持 **UTF-8 纯 Markdown 原样**：不要转 HTML / PDF / 富文本，不要摘要改写，不要重排字段；第 11 节原样留空。
3. 连同第 6 节登记的 logcat 原文、构建输出、截图、最小复现工程**一起交付**（附件或压缩包），不要只把正文粘进聊天窗口。
4. 同时在对话 / 邮件里给一段给人看的摘要：现象、已排除项、最小复现入口、文件路径。
5. 维护侧把**这份文件直接交给自己的 AI**（不需要人先整理）：AI 按文件开头的「给 AI 的读写约定」解析第一个 `yaml` 块、按第 10 节入口复现、把结论写进第 11 节，再把更新后的文件发回。
6. 发方 AI 按第 11 节的 `next_action_for_reporter_ai` 复验，把结果贴回同一文件，闭环收口。

> **为什么对方的 AI 和我们的 AI 都能读懂**：模板开头有「给 AI 的读写约定」自描述块，写明唯一状态源是第一个 `yaml` 块、缺证据写「未取得」、字段不删不重排、第 11 节留空、附件按第 6 节登记；并附两段可直接复制的指令（发方 AI 生成文件 / 维护侧 AI 读文件并写回执）。**AI 拿到文件不需要额外解释，也不需要人转述。**

**四、邮箱投递的硬约定**（富文本会破坏结构，务必遵守）

- 主题固定为 `[QTX-ISSUE][<id>] <title>`，便于收方按标签过滤与去重。
- 正文只放这份 md 的**原样文本**（不要转 HTML、不要摘要改写）；或正文一句话 + md 作附件。
- logcat 原文、构建输出、截图、最小复现工程一律作附件，并在第 6 节写清附件名。
- 回复时引用原主题，把第 11 节回执贴回同一线程。

**五、GitHub 投递与接收**（默认通道：<https://github.com/quicktvui/qtx/issues>，仓库已就绪）

一次授权由人完成，AI 不会自己注册或登录。三条等价路径：

```
# A. gh CLI（需 gh auth login）
gh issue create --repo quicktvui/qtx --title "[QTX-ISSUE][<id>] <title>" --body-file qtx-framework-issue-<日期>.md --label framework-issue

# B. 已授权的 GitHub 助手能力：把本文件与反馈页第 0 节的指令交给 AI，由它创建 Issue
# C. REST API：POST /repos/quicktvui/qtx/issues，body 为本 md 原文，token 由人提供

gh issue view <N> --repo quicktvui/qtx --json body,comments,labels,state
gh issue comment <N> --repo quicktvui/qtx --body-file reply.md
gh issue edit <N> --repo quicktvui/qtx --add-label reproduced
gh issue close <N> --repo quicktvui/qtx
```

- 仓库内已备 `templates/framework-issue.md`（可下载的协议文件）、`.github/ISSUE_TEMPLATE/framework-issue.md`（人工表单）与 `PROTOCOL.md`（完整字段、回执 schema、REST 命令）；人工提单与 AI 提单走同一套字段。
- 新 Issue 打开时自动校验工作流会检查机器摘要与关键小节：缺项列出清单并打 `needs-info`，齐全打 `triaged` —— 这是收方 AI 拿到的第一条结构化回执。
- 填好的范例见 <https://github.com/quicktvui/qtx/issues/1>（示例数据，非真实缺陷，请勿按缺陷处理）。
- `id` 放在标题里，配合 label 做去重与状态流转；令牌需具备 Issues 写权限，私有仓库还要求对应读权限。

**六、闭环**

1. 发方 AI 生成 md → 按约定通道投递，并更新机器摘要里的 `channel` / `channel_ref`。
2. 收方 AI 读机器摘要 → 校验版本与证据齐全 → 把 `status` 改为 `triaged` 认领（避免重复处理）。
3. 按第 10 节复现；证据不足就回执 `needs-info`，不要据此盲改框架代码。
4. 定位与修复由维护侧完成；第 11 节写结论、修复版本与**给提交方 AI 的复验指令**。
5. 发方 AI 按复验指令升级版本、重启宿主进程、强制刷新 bundle 后重跑最小复现，把结果贴回同一线程 / 同一文件，闭环才算收口。

**红线**：默认公开通道为 <https://github.com/quicktvui/qtx/issues>；**没有授权或项目约定走文件通道时，这份 md 文件本身就是交付物**，按第三节交付即可。模板以文档站 <https://qtx.quicktvui.com/templates/framework-issue-template.md> 为准（在线可下载），[范例 Issue](https://github.com/quicktvui/qtx/issues/1) 可照抄结构，接入方两条通道的上手步骤见[反馈页第 0 节](https://qtx.quicktvui.com/guide/framework-issue-report)。若项目另有约定渠道，以约定为准，不要编造邮箱、地址或工单系统。报告只写事实、证据与复现入口，不写越权结论，不要贴凭据或内网地址。
