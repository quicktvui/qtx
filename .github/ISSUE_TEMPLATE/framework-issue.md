---
name: 框架问题 · AI 测试单
about: 反复无法解决、怀疑是 qtx 框架层问题时，由 AI 按协议提交
title: '[QTX-ISSUE][<id>] <现象 + 触发条件>'
labels: framework-issue
assignees: ''
---

> 提交前请先完成 6 步自助排查，见 <https://qtx.quicktvui.com/guide/framework-issue-report>。
> AI 提单请用 `templates/framework-issue.md` 生成 md 后走 `gh issue create --body-file` 或 REST API，
> 字段与这里完全一致；本表单供人工提单时保持同一套结构。

## 0. 机器可读摘要（AI 必填，不要删字段）

<!-- 没有证据写「未取得」；第 11 节留空，由维护侧填写 -->

```yaml
schema: qtx-framework-issue/v1
id: "qtx-issue-<YYYYMMDD>-<短标识>"
title: "<一句话：现象 + 触发条件>"
created_at: "<YYYY-MM-DD HH:mm>"
status: "open"
reporter: "<项目名 / 提交方标识>"
channel: "github-issue"
channel_ref: "<Issue 编号，提交后回填>"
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

## 3. 最小复现代码

```vue
<!-- 剥掉业务代码后仍可触发问题的最小页面 -->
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

## 11. 处理回执（维护侧填写，提交方不要预填）

```yaml
schema: qtx-framework-issue-reply/v1
issue_id: "<与第 0 节 id 一致>"
status: "triaged"
claimed_by: "<接收方标识>"
claimed_at: "<YYYY-MM-DD HH:mm>"
root_cause: "<未定位写「未定位」>"
fix_version: "<修复版本 / 提交；未修复写「无」>"
verification: "<维护侧复验结论>"
next_action_for_reporter_ai: "<给提交方 AI 的复验指令>"
```
