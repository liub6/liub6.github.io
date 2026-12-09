# 刘博旭 · 具身智能项目展示主页（GitHub Pages 就绪）

本目录为一个可直接托管于 **GitHub Pages** 的响应式静态网站（零外部 CDN 依赖），已内置：
- `index.html`：响应式展示主页（支持桌面/移动端导航、模块流程图、1.0×/1.5×/2.0× 倍速播放与全屏弹窗放大）
- `LiuBoxu_Resume.pdf`：供主页右上角「下载简历 PDF」按钮直接下载
- `videos/` 与 `videos/posters/`：11 支已转码为 H.264 `yuv420p` + `faststart` 的网页兼容 MP4 演示视频与封面截图
- `.nojekyll` & `.github/workflows/pages.yml`：GitHub Pages 自动构建与发布配置

---

## 一、本地预览

```bash
cd /home/boxuliu/data_j/portfolio
python3 -m http.server 8080
```
浏览器访问 `http://localhost:8080` 即可测试所有视频与交互功能。

---

## 二、一键托管到 GitHub Pages（推荐流程）

1. 在 GitHub 新建一个公开仓库（推荐命名为 `<你的GitHub用户名>.github.io`，这样访问地址最简洁：`https://<你的GitHub用户名>.github.io`）。
2. 将当前文件夹推送至 `main` 分支：
   ```bash
   cd /home/boxuliu/data_j/portfolio
   git init
   git add .
   git commit -m "Deploy embodied AI portfolio"
   git branch -M main
   git remote add origin https://github.com/<你的GitHub用户名>/<你的GitHub用户名>.github.io.git
   git push -u origin main
   ```
   *(注：单支视频最大约 26 MB，均远低于 GitHub 单文件 100 MB 限制，总仓库体积约 115 MB，可直接 `git push`。)*
3. 在 GitHub 仓库页面打开 **Settings → Pages → Source**，选择 **GitHub Actions**（本目录已包含 `.github/workflows/pages.yml`，推送后约 1 分钟自动上线）。
4. 拿到正式网址后，修改 `/home/boxuliu/data_j/resume/刘博旭_简历.html` 顶部链接并重新导出 PDF，即可在简历中附带可点击的项目主页。

---

## 三、后续补充视频方法

将新视频转码为浏览器兼容格式并生成封面：
```bash
ffmpeg -y -i input.mp4 -c:v libx264 -pix_fmt yuv420p -crf 24 -preset fast \
  -movflags +faststart -vf "scale='min(1280,iw)':-2:force_original_aspect_ratio=decrease" \
  -an videos/new_demo.mp4
ffmpeg -y -ss 1.0 -i videos/new_demo.mp4 -frames:v 1 -q:v 3 videos/posters/new_demo.jpg
```
随后在 `index.html` 对应模块的 `<div class="video-grid">` 中复制一张 `<article class="video-card">` 即可。
