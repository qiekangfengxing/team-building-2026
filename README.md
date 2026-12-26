# “牛马手艺人”2026 年度团建电子邀请卡

## 一、如何挂到 GitHub Pages（3 分钟上线）

1. 在 GitHub 新建一个公开仓库（例如命名为 `team-building-2026`）。
2. 在本文件夹打开终端执行：
   ```bash
   git init
   git add index.html README.md
   git commit -m "Add 2026 invitation card"
   git branch -M main
   git remote add origin https://github.com/<你的GitHub用户名>/team-building-2026.git
   git push -u origin main
   ```
3. 打开仓库 **Settings → Pages → Branch 选择 `main` / `/ (root)` → Save**。
4. 等待 1 分钟，即可通过 `https://<你的GitHub用户名>.github.io/team-building-2026/` 在任意电脑和手机打开！

---

## 二、如何开启“多人实时同步回执 & 节目报名”

GitHub Pages 本身是纯静态网站，要跨电脑同步每个人的报名和节目单，只需在 `index.html` 顶部 `SYNC_CONFIG` 里三选一配置即可：

### 方案 1：接入 Cloudflare Worker（推荐，免费且直接在邀请卡页面内实时同步）
1. 在 Cloudflare 控制台创建一个免费 Worker，粘贴本目录下的 `cloudflare-worker.js`，并绑定一个名为 `RSVP_KV` 的 KV Namespace。
2. 把 Worker 网址填进 `index.html` 的 `SYNC_CONFIG.apiBase` 并 `git push` 即可。

### 方案 2：接入 Supabase（免费云数据库，零后端代码）
1. 在 Supabase 新建项目，创建表 `rsvps`（列：`name text primary key`, `attend text`, `perform text`, `program text`, `note text`, `updated_at timestamptz`），开启匿名读/写策略。
2. 把项目 URL 和 `anon key` 填进 `index.html` 的 `SYNC_CONFIG.supabaseUrl` 与 `supabaseAnonKey`。

### 方案 3：国内微信最省心（接入腾讯问卷 / 飞书表单）
1. 在腾讯问卷或飞书多维表格建一个 4 题表单（姓名、是否参加、是否表演节目、节目名称）。
2. 把问卷链接填进 `index.html` 的 `SYNC_CONFIG.formUrl`，页面底部回执区会自动变成一键填写按钮。
