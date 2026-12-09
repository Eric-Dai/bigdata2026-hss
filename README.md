# IEEE BigData 2026 High School Symposium

双击 `index.html` 即可在浏览器预览。网站使用静态 HTML 和 CSS，样式表和日历文件均已包含在 `assets/` 中。

## 发布到 GitHub Pages

1. 登录 GitHub，新建一个公开仓库，例如 `bigdata2026-hss`。
2. 把 `index.html`、`schedule.html` 和整个 `assets` 文件夹上传到仓库根目录，提交到 `main` 分支。
3. 打开 **Settings → Pages**，在 **Build and deployment** 中选择 **Deploy from a branch**，分支选 `main`，目录选 `/(root)`，点击 **Save**。
4. 部署完成后，在 Pages 设置中点击 **Visit site**。项目网站默认地址形如 `https://你的用户名.github.io/bigdata2026-hss/`。

后续可直接在仓库中编辑文件，提交到发布分支后，GitHub Pages 会自动更新网站。[GitHub Pages 官方说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 更新会议内容

- 完整日程在 `schedule.html`，本版依据 `HSS_2026_Presentation_Schedule_DRAFT.xlsx`。更新分场时，同时核对全天总览、房间分配和逐篇报告时间。

- **会议信息**：编辑 `index.html`。搜索 `id="program"` 更新议程，搜索 `id="dates"` 更新重要日期，搜索 `id="committee"` 更新主席，搜索 `id="contact"` 更新联系邮箱。每个导航链接对应一个同名的区块。
- **日历邀请**：若活动改期或换地点，同步更新 `assets/symposium.ics`。全天活动的 `DTEND` 填结束日期的次日。
- **外观**：页首、按钮、字体和移动端布局均可在 `assets/style.css` 中调整。
- **核对来源**：内容依据 2026 年 12 月 9 日查看的[研讨会官方页面](https://bigdataieee.org/BigData2026/high-school-symposium/)、[主会议日程](https://bigdataieee.org/BigData2026/program/)和[会场页面](https://bigdataieee.org/BigData2026/attending/venue/)。具体报告、海报和家长论坛安排以组委会更新为准。
- 页首使用提供的 Visit Phoenix 照片 `assets/phoenix-sunset.png`。横幅在页面中裁切，原图保留 2560 × 1600 分辨率。
- 两位主席的照片随网站保存在 `assets/` 中。照片、姓名、职称和学校信息取自[研讨会官方页面](https://bigdataieee.org/BigData2026/high-school-symposium/#chairs)。
