# QTX 框架问题测试单

> 由 AI 在完成自助排查、确认「疑似框架层问题」后填写。
> **这份 md 是协议，不是邮件正文**：它既是发方 AI 的输出，也是收方 AI 的输入。通道（GitHub Issue / 邮箱 / 共享目录）可以换，文件格式不变。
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
channel: "github-issue"       # github-issue | email | shared-path
channel_ref: "<Issue 编号，提交后回填；未约定写「未指定」>"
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
| 回执通道 | `<Issue 评论 / 原邮件回复 / 原文件回写；与第 0 节 channel 保持一致>` |

---

## 投递与闭环

**默认通道**：<https://github.com/quicktvui/qtx/issues>。协议字段以在线的文档站模板 <https://qtx.quicktvui.com/templates/framework-issue-template.md> 为准，判定流程见 <https://qtx.quicktvui.com/guide/framework-issue-report>。

**发方 AI**：

```bash
gh issue create --repo quicktvui/qtx --title '[QTX-ISSUE][<id>] <现象 + 触发条件>' --body-file qtx-framework-issue-<日期>.md --label framework-issue
```

没有 `gh` 时用 REST API（`POST /repos/quicktvui/qtx/issues`）或已授权的 GitHub 连接器；完整命令见 PROTOCOL.md。

**收方 AI**：

```bash
gh issue view <N> --repo quicktvui/qtx --json body,comments,labels,state
gh issue comment <N> --repo quicktvui/qtx --body-file reply.md
gh issue edit <N> --repo quicktvui/qtx --add-label reproduced
gh issue close <N> --repo quicktvui/qtx
```

**状态机**：`open → triaged → reproduced → fixed`，旁支 `needs-info` / `declined` / `duplicate`。新 Issue 打开时自动校验工作流会检查机器摘要与第 3 / 5 / 7 / 10 / 11 节，缺项列出清单并打 `needs-info`。

**闭环**：发方投递并回填 `channel_ref` → 收方读机器摘要并认领 → 按第 10 节复现（证据不足回 `needs-info`，不要盲改框架代码）→ 维护侧在第 11 节写结论、修复版本与给提交方 AI 的复验指令 → 发方 AI 按指令升级版本、重启宿主、强制刷新后重跑最小复现，结果贴回同一条 Issue。

**通道可换**：邮箱兜底时主题固定 `[QTX-ISSUE][<id>] <title>`、正文为 md 原样或 md 附件、日志截图作附件；共享目录时把第 11 节回写进同一文件。格式一律不变。

**红线**：报告只写事实、证据与复现入口，不写越权结论；不要贴凭据、内网地址或用户隐私数据。判定流程见 <https://qtx.quicktvui.com/guide/framework-issue-report>。
