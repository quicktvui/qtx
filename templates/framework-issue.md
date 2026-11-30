# QTX 框架问题测试单

> 由 AI 在完成自助排查、确认「疑似框架层问题」后填写。
> **这份 md 是协议，不是邮件正文**：它既是发方 AI 的输出，也是收方 AI 的输入。默认通道为 <https://github.com/quicktvui/qtx/issues>；换通道（邮箱 / 共享目录）时文件格式不变。**接入方不需要自己填这 11 节**——把[反馈页第 0 节的指令](https://qtx.quicktvui.com/guide/framework-issue-report)交给 AI 助手即可。
> 只写可复现的事实与证据；没有证据的字段写「未取得」，不要删除字段。
> 不要写「已修复」「根因是…」「建议改某行源码」等越权结论；第 11 节由接收方 AI 或维护者填写，提交方不要预填。

## 0. 提交信息

**机器可读摘要（AI 必填）**：文件里第一个 `yaml` 代码块是唯一状态源，接收方 AI 先读这里再读正文。字段值用双引号包裹，布尔值不要加引号。

```yaml
schema: qtx-framework-issue/v1
id: "qtx-issue-<YYYYMMDD>-<短标识>"
title: "<一句话：现象 + 触发条件>"
created_at: "<YYYY-MM-DD HH:mm>"
status: "open"                 # open | triaged | needs-info | reproduced | fixed | declined | duplicate
reporter: "<项目名 / 提交方标识>"
channel: "<email | shared-path | github-issue>"   # 本次实际投递通道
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

**一、协议层（唯一必选）**：保存为 `qtx-framework-issue-<日期>.md`，`id` 全局唯一、且在同一问题的整个生命周期内不变。机器摘要里的 `status` 与 `channel_ref` 用于枚举、认领与去重。换通道不改动文件里的任何字段。

**二、通道层（按项目阶段选一个）**

| 通道 | 发方 AI 直接投递 | 收方 AI 直接读取与回写 | 状态 / 去重 | 适用时点 |
| --- | --- | --- | --- | --- |
| 邮箱 | 可以：md 作正文原样粘贴或作附件，AI 可直接发信 | 需要人把邮件找出来再交给 AI；邮件里无法回写 | 无 | 仓库未建时的兜底 |
| 共享目录 / 云文档 | 可以：写入文件并更新索引 | 可以：扫索引、认领、把第 11 节回写进同一文件 | 文件内 `status` + 索引 | 内部团队，人工搬运最少 |
| GitHub Issue | 可以：`gh issue create --body-file <本文件>`，或 REST API / 已授权的 GitHub 连接器 | 可以：`gh issue view --json` 读、评论写回执、label 改状态 | Issue 编号 + label + state 天然状态机 | 仓库建好后的首选，最接近 AI ↔ AI |

**三、邮箱投递的硬约定**（富文本会破坏结构，务必遵守）

- 主题固定为 `[QTX-ISSUE][<id>] <title>`，便于收方按标签过滤与去重。
- 正文只放这份 md 的**原样文本**（不要转 HTML、不要摘要改写）；或正文一句话 + md 作附件。
- logcat 原文、构建输出、截图、最小复现工程一律作附件，并在第 6 节写清附件名。
- 回复时引用原主题，把第 11 节回执贴回同一线程。

**四、GitHub 投递与接收**（默认通道：<https://github.com/quicktvui/qtx/issues>，仓库已就绪）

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

**五、闭环**

1. 发方 AI 生成 md → 按约定通道投递，并更新机器摘要里的 `channel` / `channel_ref`。
2. 收方 AI 读机器摘要 → 校验版本与证据齐全 → 把 `status` 改为 `triaged` 认领（避免重复处理）。
3. 按第 10 节复现；证据不足就回执 `needs-info`，不要据此盲改框架代码。
4. 定位与修复由维护侧完成；第 11 节写结论、修复版本与**给提交方 AI 的复验指令**。
5. 发方 AI 按复验指令升级版本、重启宿主进程、强制刷新 bundle 后重跑最小复现，把结果贴回同一线程 / 同一文件，闭环才算收口。

**红线**：默认公开通道为 <https://github.com/quicktvui/qtx/issues>；模板以文档站 <https://qtx.quicktvui.com/templates/framework-issue-template.md> 为准（在线可下载），[范例 Issue](https://github.com/quicktvui/qtx/issues/1) 可照抄结构，接入方三步上手见[反馈页第 0 节](https://qtx.quicktvui.com/guide/framework-issue-report)。若项目另有约定渠道，以约定为准，不要编造邮箱、地址或工单系统。报告只写事实、证据与复现入口，不写越权结论，不要贴凭据或内网地址。
