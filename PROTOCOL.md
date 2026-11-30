# 框架问题反馈协议 v1

本文件定义**两个 AI 之间交接问题**的完整约定。目标是：接入方的 AI 直接产出可复现的测试单，维护侧的 AI 直接读取、认领、复现并写回结论，人只做一次授权和看结论。

## 1. 三层模型

| 层 | 是什么 | 是否必须 |
| --- | --- | --- |
| 协议 / 载荷 | `templates/framework-issue.md` 生成的结构化 md：头部 `yaml` 机器摘要 + 正文 0~10 节 + 第 11 节回执区 | **必选，只有一套格式** |
| 通道 | GitHub Issue（默认）/ 邮箱 / 共享目录 | 选一个，格式不变 |
| 状态 | 机器摘要里的 `status`、标题里的 `id`、Issue 的 label 与 state | 让双方 AI 能枚举、认领、去重 |

**md 是协议，不是邮件正文**。换通道不改文件里的任何字段，这样从邮箱迁到 GitHub 不需要重写报告，AI 的解析逻辑也不用改。

## 2. 机器摘要（文件里第一个 `yaml` 代码块）

接收方 AI 先读这里，再读正文。字段值用双引号包裹，布尔值不加引号；没有证据写「未取得」，**不要删字段**。

| 字段 | 含义 |
| --- | --- |
| `schema` | 固定 `qtx-framework-issue/v1` |
| `id` | 全局唯一，同一问题全生命周期不变，写进 Issue 标题 |
| `title` | 一句话：现象 + 触发条件 |
| `created_at` | 提交时间 |
| `status` | `open` / `triaged` / `needs-info` / `reproduced` / `fixed` / `declined` / `duplicate` |
| `reporter` | 项目名 / 提交方标识 |
| `channel` | `github-issue` / `email` / `shared-path` |
| `channel_ref` | Issue 编号 / 邮件主题 / 共享路径 |
| `environment` | `npm_package` / `runtime_component` / `plugin` / `device` / `host` |
| `doc_refs` | 本次读过的文档站 URL |
| `evidence` | `logcat` / `build_output` / `screenshots` 是否存在 |

`runtime_component` 与 `plugin` 尤其重要：JS 包与设备装载的原生插件是两条独立产物线，很多「组件不渲染」实际是版本错配，不是框架缺陷。

## 3. 正文字段（0~10 节）

| 节 | 内容 |
| --- | --- |
| 0 | 提交信息表（与机器摘要一致） |
| 1 | 问题标题 |
| 2 | 复现步骤（含命令 / URI / 入口） |
| 3 | 最小复现代码或最小数据 |
| 4 | 预期 / 实际，分两行写可观察结果 |
| 5 | 对照实验：一次只改一个变量，记录 A / B 结果差异 |
| 6 | 运行时证据：logcat 原文、构建输出、截图与画面描述 |
| 7 | 已排除项：版本、缓存 / 宿主重启、用法、业务干扰、已知边界 |
| 8 | 判定依据：为什么倾向框架层，引用哪条契约 |
| 9 | 影响范围与临时规避 |
| 10 | 建议维护者复验的入口（照着做就能复现） |

报告只写事实、证据与复现入口，**不要**写「已修复」「根因是…」「建议改某行源码」。

## 4. 处理回执（第 11 节，维护侧填写）

提交方不要预填，也不要删除这一节。回执同样带机器可读块：

| 字段 | 含义 |
| --- | --- |
| `schema` | 固定 `qtx-framework-issue-reply/v1` |
| `issue_id` | 与第 0 节 `id` 一致 |
| `status` | `triaged` / `needs-info` / `reproduced` / `fixed` / `declined` / `duplicate` |
| `claimed_by` / `claimed_at` | 谁在什么时间认领 |
| `root_cause` | 未定位写「未定位」 |
| `fix_version` | 修复版本 / 提交；未修复写「无」 |
| `verification` | 维护侧复验结论 |
| `next_action_for_reporter_ai` | **给提交方 AI 的复验指令**：升级到的版本、重启宿主进程、强制刷新 bundle、最小复现入口、判定通过的可见变化 |

最后一项是闭环的关键：提交方 AI 拿到它就能自动复验，不需要人再翻译一遍。

## 5. 状态机

`open → triaged → reproduced → fixed`，旁支 `needs-info`（证据不足）/ `declined`（判定为业务、环境、缓存或已知边界）/ `duplicate`。

Issue 侧用 label 表达同样状态，见 [README.md](README.md)。新建 Issue 时自动校验工作流会检查机器摘要与关键小节：缺项列清单并打 `needs-info`，齐全打 `triaged` 并留一条给收方 AI 的指令。

## 6. 发方 AI：三种提交方式

### A. GitHub 连接器 / MCP
把生成好的 md 和 [README.md](README.md) 里的指令一起交给 AI，让它用已连接的 GitHub 能力创建 Issue。

### B. `gh` CLI

```bash
gh auth login   # 一次性，由人完成
gh issue create --repo quicktvui/qtx --title '[QTX-ISSUE][<id>] <现象 + 触发条件>' --body-file qtx-framework-issue-<日期>.md --label framework-issue
```

### C. REST API（零依赖，适合 CI）

```bash
TITLE='[QTX-ISSUE][<id>] <现象 + 触发条件>'
FILE=qtx-framework-issue-<日期>.md
node -e '
  const fs = require("fs");
  const body = fs.readFileSync(process.env.FILE, "utf8");
  const payload = JSON.stringify({ title: process.env.TITLE, body, labels: ["framework-issue"] });
  fetch("https://api.github.com/repos/quicktvui/qtx/issues", {
    method: "POST",
    headers: {
      Authorization: "Bearer " + process.env.GITHUB_TOKEN,
      Accept: "application/vnd.github+json",
      "Content-Type": "application/json"
    },
    body: payload
  }).then(async (r) => {
    const j = await r.json();
    if (!r.ok) { console.error(r.status, j); process.exit(1); }
    console.log(j.html_url);
  });
'
```

`GITHUB_TOKEN` 由人提供，不要写进报告或提交到仓库。公开仓库提 Issue 只需一个已登录账号的 token；私有仓库还需对应读权限。

## 7. 收方 AI：读取与回写

```bash
gh issue view <N> --repo quicktvui/qtx --json body,comments,labels,state
gh issue comment <N> --repo quicktvui/qtx --body-file reply.md
gh issue edit <N> --repo quicktvui/qtx --add-label reproduced
gh issue close <N> --repo quicktvui/qtx
```

REST 等价路径：`GET /repos/quicktvui/qtx/issues/<N>`、`POST /repos/quicktvui/qtx/issues/<N>/comments`、`PATCH /repos/quicktvui/qtx/issues/<N>`。

## 8. 闭环

1. 发方 AI 生成 md → 投递 → 回填 `channel_ref`（Issue 编号）。
2. 自动校验 / 收方 AI 读机器摘要 → 把状态改为 `triaged` 认领，避免重复处理。
3. 按第 10 节复现；证据不足回 `needs-info` 并列出缺项，**不要盲改框架代码**。
4. 维护侧定位与修复 → 第 11 节写结论、修复版本、给提交方 AI 的复验指令 → 改 label / 关单。
5. 发方 AI 按复验指令升级版本、重启宿主进程、强制刷新 bundle，重跑最小复现，把结果贴回同一条 Issue，闭环收口。

## 9. 通道可换

| 通道 | 发方 AI | 收方 AI | 适用 |
| --- | --- | --- | --- |
| **md 文件交付** | 生成 `qtx-framework-issue-<日期>.md`（`channel: file`）连同源日志 / 截图一起交给开发者 | 把文件直接交给自己的 AI，解析后把第 11 节写回同一文件再发回 | **无授权 / 内网 / 邮件 IM 场景首选** |
| GitHub Issue（默认） | md 原样作 body | 读 body / comments、label 改状态 | 有仓库并已完成授权 |
| 邮箱 | 主题 `[QTX-ISSUE][<id>] <title>`，正文原样 md 或 md 附件，日志截图作附件 | 要人把邮件找出来再交给 AI；回执贴回同一线程 | 只能发邮件时的兜底 |
| 共享目录 / 云文档 | 写文件并更新索引 | 扫索引、认领、把第 11 节回写进同一文件 | 内部团队，人工搬运最少 |

### 9.1 文件通道：怎么让双方的 AI 都读懂这份 md

`templates/framework-issue.md` 开头有「给 AI 的读写约定」自描述块，把协议写成表格并附两段可直接复制的指令（发方 AI 生成文件 / 维护侧 AI 读文件并写回执）。关键约定：

| 约定 | 含义 |
| --- | --- |
| 第一个 `yaml` 代码块是唯一状态源 | 收方 AI 先解析它，不从标题、表格或散文里猜字段值 |
| 字段一个不删，缺证据写「未取得」 | 收方 AI 见到「未取得」就列 `needs-info`，不硬猜 |
| 第 11 节原样留空 | 维护侧 AI 把结论写进这里，正文证据保持不动 |
| UTF-8 纯 Markdown，不转 HTML / PDF / 富文本，不摘要改写、不重排字段 | 两边 AI 读到同一份结构，不会被富文本改写 |
| 附件按第 6 节登记文件名，随 md 一起交付 | 收方 AI 按登记名找证据，缺了就列入缺项清单 |
| `id` 全局唯一且全生命周期不变 | 双方 AI 用它去重、关联回执与后续复验 |

**交付流程**：发方 AI 生成文件与附件清单 → 人把文件发给我们（邮件 / 共享目录 / IM）→ 维护侧把文件**直接交给自己的 AI**（不需人先整理或转述）→ AI 按第 10 节复现、把结论写进第 11 节 → 更新后的文件发回 → 发方 AI 按 `next_action_for_reporter_ai` 复验并把结果贴回同一文件。也可以把这份文件转成一条 GitHub Issue，回到公开通道。

**交付注意**：文件保持原样、附件一起给、不要只把正文粘进聊天窗口；没有授权时这份 md 文件本身就是交付物。

## 10. 边界

- 提单前先完成 6 步自助排查；判定流程见 <https://qtx.quicktvui.com/guide/framework-issue-report>。
- 不要贴凭据、内网地址、私有仓库链接或用户隐私数据；日志中的敏感信息先脱敏。
- 一份报告可含多个问题，但每个问题独立写全「复现 / 预期 / 实际 / 证据 / 已排除项」。
- `id` 一旦生成不再变动；重复问题用 `duplicate` 指向原 Issue，不要另起一份。
