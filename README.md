# 记一笔 · 长期托管包

极简个人记账 PWA。纯静态，三个文件即可运行，数据存浏览器 `localStorage`。

## 功能

- **记账**：金额、日期、时间、备注、分类。
- **分类管理**（记账页「分类管理」）：可新增 / 删除自定义分类、改名；每个分类可用内置图标或上传图片当图标；勾选「固定显示」最多 **8 个**常驻，其余收进「更多」。
- **明细搜索**：顶部搜索框按**备注或分类名**模糊搜索；下方分类标签点一下即按分类筛选，汇总卡显示筛选笔数与合计。
- **统计**：按月看各分类金额与占比。
- **数据备份**：导出 / 导入 JSON，分类与图标一并备份。
- **备份码（免后端）**：生成一串备份码（可复制/下载 txt），换设备或换了网址时粘贴即可完整恢复——不依赖任何服务器。
- **备份提醒**：统计页显示上次备份时间，超过 7 天会红色提醒。
- **添加到桌面**：未安装时自动弹窗提示「添加到主屏幕 / 桌面」（iOS 给分步指引）；已安装则正常静默使用。应用图标使用 `baby.png` 生成的 192/512 PNG。

> 分类数据存 `expense_pwa_categories_v2`，记录存 `expense_pwa_records_v1`；旧版的分类改名会自动迁移。

## 文件说明

| 文件 | 作用 |
|---|---|
| `index.html` | 应用主体（单文件，内联 CSS/JS） |
| `manifest.json` | PWA 清单 |
| `icon.svg` | 图标 |
| `404.html` | 回退页（内容同 index.html，防子路径访问 404） |
| `.nojekyll` | 关掉 GitHub Pages 的 Jekyll 处理，避免以下划线开头的文件被忽略 |

> 所有引用都是相对路径，`manifest.json` 用 `"./"`，因此可以直接放在 `用户名.github.io/仓库名/` 这种子路径下，无需改代码。

## 方案 A：GitHub Pages（推荐）

1. 新建仓库（Public），名字随意，例如 `bookkeeping`。
2. 把本目录所有文件推到 `main` 分支的根目录。
3. 仓库 → Settings → Pages → Source 选 `Deploy from a branch`，分支 `main` / 目录 `/ (root)`，保存。
4. 等 1–2 分钟，访问 `https://<你的用户名>.github.io/bookkeeping/` 即为长期地址。

命令行推送（在能访问 GitHub 的机器上）：

```bash
git init
git add .
git commit -m "deploy: 记一笔"
git branch -M main
git remote add origin https://github.com/<用户名>/bookkeeping.git
git push -u origin main
```

## 方案 B：Gitee Pages

1. 新建仓库并推送上述文件。
2. 仓库 → 服务 → Gitee Pages → 部署（需实名认证）。
3. 地址为 `https://<用户名>.gitee.io/<仓库名>/`。

## 方案 C：GitCode Pages

1. 新建仓库并推送文件。
2. 在仓库设置里开启 Pages，选择 `main` 分支根目录。
3. 地址形如 `https://<用户名>.gitcode.io/<仓库名>/`。

## 数据迁移提醒（重要）

`localStorage` 按域名隔离，换到新地址后旧账目不会自动带过去：

1. 先在**旧地址**打开 App，用「导出/备份」导出一份 JSON；
2. 到**新地址**用「导入/恢复」导入这份 JSON；
3. 之后定期导出一次做备份（换设备、清缓存前尤其要导出）。
