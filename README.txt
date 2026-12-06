日语闯关学习 V4 · GitHub Pages / iPhone 离线版

文件：
- index.html：完整学习网站
- manifest.webmanifest：主屏幕安装信息
- sw.js：离线缓存
- icon-192.png / icon-512.png：应用图标

GitHub Pages 部署：
1. 登录 GitHub，点击右上角 + → New repository。
2. 仓库名可填 nihongo-quest，选择 Public，创建仓库。
3. 解压本 ZIP，进入 nihongo_quest_pwa 文件夹。
4. 在仓库页面点 Add file → Upload files，把文件夹内所有文件（不是外层文件夹）拖进去，确保 index.html 位于仓库根目录。
5. 点击 Commit changes。
6. 打开仓库 Settings → Pages。
7. 在 Build and deployment 中选择 Deploy from a branch；Branch 选 main，文件夹选 /(root)，点 Save。
8. 等待部署完成，网址通常是 https://你的GitHub用户名.github.io/nihongo-quest/ 。

iPhone 离线使用：
1. 用 iPhone Safari 打开部署网址并保持联网，等待页面加载完成。
2. 点分享 → 添加到主屏幕。
3. 从主屏幕图标打开一次，确保页面及离线缓存已经建立。
4. 再开启飞行模式测试。之后学习可离线使用。

提示：GitHub Pages 是 HTTPS 静态托管，支持 Service Worker。首次部署/安装/更新缓存需要联网。清理 Safari 网站数据可能会清除缓存和本地学习进度；请定期在学习计划页面导出 JSON 备份。
