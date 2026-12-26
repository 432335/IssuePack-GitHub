<p align="center">
  <img src="./cover.png" alt="GitHub AI Context Packer：将 Issue 和 Pull Request 合并为 Markdown" width="100%">
</p>

<h1 align="center">GitHub AI Context Packer</h1>

<p align="center">
  <strong>从 GitHub 讨论到 AI 上下文，不用逐条复制。</strong><br>
  在侧边栏选中一条或多条 Issue / PR，预览、复制或下载完整的 Markdown。
</p>

<p align="center">
  <code>v1.0.0</code> · <code>Edge / Chrome</code> · <code>Manifest V3</code> · <code>本地处理</code>
</p>

<p align="center">
  <a href="#快速安装">快速安装</a> ·
  <a href="#使用指南">使用指南</a> ·
  <a href="#输出示例">输出示例</a> ·
  <a href="#隐私与权限">隐私与权限</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="#开发与验收">开发与验收</a>
</p>

---
##浏览器扩展
**排查一个 Bug，要把原始报告、复现步骤和修复讨论一起发给 AI？** 在仓库的 Issues 列表中勾选相关条目，扩展会依次读取正文和已加载的评论，提取代码块和关联链接，合并成一份带来源的 Markdown。

## 快速安装

不需要 Node.js、依赖安装或构建。用浏览器直接加载项目目录即可。

1. **准备文件**：解压 `GitHub-AI-Context-Packer-1.0.0.zip`，或从 GitHub 选择 **Code → Download ZIP** 并解压。
2. **加载扩展**：打开 `edge://extensions`（Chrome 使用 `chrome://extensions`），开启 **开发人员模式**，点击 **加载解压缩的扩展**。
3. **选择目录**：选择直接包含 `manifest.json` 的文件夹。
4. **开始使用**：打开 GitHub 的 Issue 或 PR，点击工具栏上的扩展图标。找不到图标时，打开浏览器的 **扩展** 菜单并固定它。

> [!TIP]
> 需要支持 `chrome.sidePanel.open` 的浏览器，例如 Chrome 116 或更高版本。安装后无需额外登录，扩展使用当前浏览器的 GitHub 会话。

## 使用指南

| 页面 | 示例路径 | 点击扩展图标后 |
| --- | --- | --- |
| Issue 详情 | `/owner/repo/issues/123` | 自动生成预览 |
| PR 详情 | `/owner/repo/pull/42` | 自动生成预览 |
| 仓库列表 | `/owner/repo/issues` 或 `/owner/repo/pulls` | 显示可勾选的条目 |

### 01 · 复制单条讨论

在详情页点击扩展图标，核对预览中的标题、正文和评论数。点击 **复制为 AI 上下文** 粘贴到聊天窗口，或点击 **下载 .md** 保存同一份文本。

> [!NOTE]
> 只读取已加载的评论。需要更多内容时，先在 GitHub 手动展开 **Load more**，再点击 **重新抓取**。切换标签页不会自动替换预览。

### 02 · 跨页合并多条讨论

1. 在仓库的 **Issues** 或 **Pull requests** 列表页点击扩展图标。
2. 如需跨页，选择后续 **1、2、3、5 或 10 页**，点击 **加载后续页**。例如当前页再加载 2 页，最多得到 3 页。
3. 逐条勾选，或使用 **全选本页**、**全选已加载条目**。新页默认不选，原有选择保留，重复编号只出现一次。
4. 点击 **抓取所选正文和评论**。扩展逐条在后台加载详情，按列表顺序合并，并在末尾列出失败条目。
5. 复制或下载结果。点击 **返回选择** 可调整勾选；**重新抓取** 会重置列表和选择。

分页沿用 GitHub 的下一页链接，保留当前筛选和排序。到达末页、找不到下一页链接或遇到重复链接时停止。点击 **停止并返回选择** 后不会开始下一条，当前请求仍会完成或超时。

### 03 · 按标题保存附件和图片

**默认关闭，仅在当前侧边栏会话内生效。** 在单条预览中勾选后立即提交下载；在列表中预先勾选，则在批量抓取完成后提交。

- 根据对应标题命名，例如 `修复登录错误-1.png`、`修复登录错误-2.pdf`。同一批次的重复链接只提交一次。
- 只识别 GitHub 附件及部分旧版 GitHub 图片链接，不下载外站图片、头像或普通网页链接。
- 无法识别或不在允许列表中的扩展名使用 `.bin`。同名文件由浏览器自动改名。
- **已提交** 不等于下载完成。请在 `edge://downloads` 核对结果，打开文件前确认来源。

## 输出示例

| 导出内容 | 文件名示例 |
| --- | --- |
| 单条 Issue | `owner-repo-issue-123.md` |
| 单条 PR | `owner-repo-pr-42.md` |
| 批量合并，成功抓取 3 条 | `owner-repo-issue-batch-3.md` |

<details>
<summary><strong>展开查看完整 Markdown 示例</strong></summary>


````markdown
# Issue: 登录后页面空白
- URL: https://github.com/owner/repo/issues/123
- Repo: owner/repo
- Type: Issue
- State: open
- Author: alice
- Created: 2026-01-01T08:00:00Z
- Labels: bug
- Assignees: —

## Description

刷新后恢复正常，可能与 #120 有关。

## Comments (1)

### @bob · 2026-01-01T09:00:00Z

在控制台检查当前路径：

console.log(location.pathname);

## Referenced Code

```js
console.log(location.pathname);
```

## Linked Issues/PRs

- #120 https://github.com/owner/repo/issues/120
````

</details>

正文和评论使用页面文本，不还原原始 Markdown。代码块单独汇总，尽量识别语言。引用按仓库和编号去重；纯文本 `#120` 没有明确链接时只保留编号，不猜测类型。

## 隐私与权限

**本地处理，不调用 AI API，不上传内容，不做遥测、云同步或历史记录。** 扩展使用浏览器现有的 GitHub 会话，不要求额外登录。

| 操作 | 数据去向 |
| --- | --- |
| 读取当前页 | 从已加载的 DOM 提取内容，在内存和侧边栏中处理 |
| 分页或批量抓取 | 后台加载用户选择的 GitHub 列表页或详情页 |
| 复制或下载 | 写入系统剪贴板，或保存到本地文件 |
| 自动下载附件 | 开启后由浏览器请求对应的附件资源 |

> [!WARNING]
> **私有仓库也可能被读取。** 粘贴到外部服务前，请检查密钥、个人信息及评论中的不可信指令。

<details>
<summary><strong>查看扩展申请的权限</strong></summary>


| 权限 | 用途 |
| --- | --- |
| `activeTab` | 点击图标时访问当前标签页 |
| `scripting` | 按需注入本地抓取脚本 |
| `sidePanel` | 打开侧边栏和展示预览 |
| `downloads` | 保存 Markdown 和用户选择的附件 |
| `https://github.com/*` | 读取 GitHub 仓库列表和详情页 |

</details>

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 清单文件丢失或不可读取 | 返回上一级，选择包含 `manifest.json` 的目录，而不是 `icons`。 |
| 点击后没有预览 | 确认是 `github.com` 仓库列表或详情页，等待加载完成后点击 **重新抓取**。不支持全站搜索、自建 GitHub Enterprise 或 PR 的 Files changed 子页。 |
| 评论数量偏少 | 手动展开更多评论再抓取。扩展不加载隐藏评论，也不提取 PR diff。 |
| 没有下一页按钮 | 检查当前筛选结果是否已到末页。若 GitHub 没有提供可识别的下一页链接，可手动翻页后重新抓取。 |
| 作者、标签或时间缺失 | 缺失值显示为“—”或“未知作者”。GitHub 页面结构变化也可能导致字段缺失或抓取失败。 |
| 出现临时标签页 | 分页和批量抓取会在后台加载页面。已切换到或跳转到其他地址的标签页会保留。 |
| 复制或下载失败 | 检查浏览器权限，或手动选中预览文本复制。下载状态可在 `edge://downloads` 查看。 |

## 开发与验收

原生 JavaScript 与 CSS，无框架、无构建工具。修改文件后，在扩展管理页点击 **重新加载**，再刷新 GitHub 标签页。

<details>
<summary><strong>项目结构与调试</strong></summary>


| 文件 | 职责 |
| --- | --- |
| `manifest.json` | 扩展入口、版本和权限 |
| `background.js` | 打开侧栏、检查 URL、管理临时标签页及附件命名 |
| `content.js` | 解析页面 DOM、下一页链接、代码、引用与附件 |
| `sidepanel.html`、`sidepanel.css`、`sidepanel.js` | 选择、预览、格式化、复制与下载 |

调试时，在扩展管理页检查 **Service Worker** 控制台；右键侧边栏选择 **检查**。如有 Node.js，可在项目根目录运行：

```sh
node --check background.js
node --check content.js
node --check sidepanel.js
```

</details>

<details>
<summary><strong>自定义图标（可选）</strong></summary>


默认使用浏览器图标。要替换它，在项目根目录创建 `icons` 文件夹，放入 16、32、48、128 像素的正方形 PNG。将以下字段合并到 `manifest.json`，保留其他配置，然后重新加载扩展。

```json
{
  "icons": {
    "16": "icons/icon-16.png",
    "32": "icons/icon-32.png",
    "48": "icons/icon-48.png",
    "128": "icons/icon-128.png"
  },
  "action": {
    "default_title": "打包为 AI 上下文",
    "default_icon": {
      "16": "icons/icon-16.png",
      "32": "icons/icon-32.png"
    }
  }
}
```

</details>

<details>
<summary><strong>验收清单</strong></summary>


- [ ] **安装与入口**：加载目录后显示 1.0.0；点击图标打开侧栏。
- [ ] **详情页**：核对 Issue 元数据与评论；切换到已合并的 PR，确认 `Type: PR` 和 `State: merged`。
- [ ] **代码与引用**：核对代码语言和内容，重复引用只出现一次。
- [ ] **复制与下载**：按钮短暂显示“已复制”，剪贴板和 UTF-8 文件均与预览一致。
- [ ] **分页与批量**：先选一条再加载两页，确认保留选择、去重、末页停止。合并两条，核对评论总数、文件名和临时标签页清理。
- [ ] **附件**：默认不下载；勾选后核对标题、序号、扩展名和重复链接处理。
- [ ] **错误与恢复**：非支持页面清空预览并禁用导出；缺失字段不导致白屏。恢复权限后重新抓取。
- [ ] **控制台与网络**：无未捕获异常；区分网页自身请求和扩展请求，单条抓取不应额外请求远程资源。

</details>

**后续路线图**：可选本地历史记录、跨仓库合并、自定义模板与字段选择、JSON 导出。

<p align="center"><a href="#github-ai-context-packer">返回顶部 ↑</a></p>
