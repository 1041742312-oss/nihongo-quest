日语闯关学习 V5 · GitHub Pages / iPad 离线版

V5 更新：闯关地图中的每一关都有独立的“考试跳过本关”按钮。该关考试答对至少 80% 即可将本关标记为完成，并按正常顺序解锁下一关。考试只针对单关内容，不是 N5/N4 阶段跳级考试。

文件：
- index.html：完整学习网站
- manifest.webmanifest：主屏幕安装信息
- sw.js：离线缓存
- icon-192.png / icon-512.png：应用图标

GitHub Pages 部署：
1. 登录 GitHub，点击右上角 + → New repository。
2. 仓库名可填 nihongo-quest，选择 Public，创建仓库。
3. 解压本 ZIP，把其中所有文件上传到仓库根目录，确保 index.html 位于最外层。
4. 点击 Commit changes。
5. 打开仓库 Settings → Pages。
6. 在 Build and deployment 中选择 Deploy from a branch；Branch 选 main，文件夹选 /(root)，点 Save。
7. 等待部署完成，网址通常是 https://你的GitHub用户名.github.io/nihongo-quest/ 。

iPad 离线使用：
1. 用 iPad Safari 打开部署网址并保持联网，等待页面完整加载。
2. 点分享 → 添加到主屏幕；如有“作为 Web App 打开”选项可开启。
3. 从主屏幕图标打开一次，确保页面及离线缓存已经建立。
4. 开启飞行模式测试。首次部署、首次缓存和版本更新需要联网。

提示：学习进度保存在本机浏览器，清理 Safari 网站数据可能会清除缓存和学习进度；请定期导出 JSON 备份。
