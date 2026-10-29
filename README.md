# 音乐空间 · 静态曲库

站点：https://e2129.github.io/audio/

此仓库只包含静态 HTML、JSON 和 MP3/LRC。GitHub Pages 从 `main` 分支根目录发布，
无需 Python 服务、动态 API 或第三方运行库。

- `index.html`：静态文件夹索引与浏览器原生音频控件。
- `library.json`、`songs.json`：安卓播放器使用的曲库文件。
- `media/`：按原始目录组织的音频和歌词。
- `legacy.html`、`mp3/`：部署前页面和媒体，保留供旧链接使用。
- `.nojekyll`：直接发布静态文件，不通过 Jekyll 处理。

安卓设置中的后端地址为 `https://e2129.github.io/audio`；
需要支持站点子路径的播放器版本（WeMM 7.0 或更新版本）。
目录显示隐藏“两位数字＋空格”的排序前缀，真实 URL 和顺序不变。
网页提供原生音频播放和 LRC 链接；同步高亮歌词及自动下一首由安卓应用提供。

## 更新静态曲库

在 WeMM 工程整理 `MultiMedia` 中的 MP3/LRC 后运行：

```powershell
python .\MultiMedia\build_static.py --base-path /audio
```

将生成的 `.site` 中 `index.html`、`library.json`、`songs.json`、`media` 同步到本仓库根目录，
提交并推送到 `main`。删除媒体时也应同步移除本仓库对应的旧文件。
不要复制生成目录标记 `.generated-by-wemm`，也不要修改或删除 `.git`、旧版 `mp3` 目录。
如果还要使用本地根路径服务，复制发布文件后再运行不带参数的生成脚本恢复本地产物。

仓库和 Pages 站点是公开的，发布资源会公开可读；请仅上传你有权公开分发的内容。
