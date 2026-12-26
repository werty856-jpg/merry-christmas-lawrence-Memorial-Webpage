# Merry Christmas, Mr. Lawrence · 致敬坂本龙一

> 一个致敬坂本龙一与电影《圣诞快乐，劳伦斯先生》(Merry Christmas, Mr. Lawrence, 1983) 的互动纪念页。
> 雪夜 · 琴声 · 贺卡 · 烛光

![cover](assets/og-cover.png)

## 页面功能

- **雪夜里的琴声** — 跟着简谱弹奏 / 用键盘弹琴，带实时分数与连击 HUD
- **写一张圣诞贺卡** — 填写收件人、署名与留言，可上传照片、添加贴纸，选择主题与版式（Classic / Vinyl / Window），一键生成预览、保存图片、分享链接与二维码
- **致敬** — 他是谁 / 与这部电影 / 影响与纪念
- **烛光** — 为坂本龙一点亮一支蜡烛（点亮数量保存在本地浏览器）
- **彩蛋** — 页面里藏着一些小彩蛋
- **多语言** — 简体中文 / English / 日本語 一键切换
- **背景音乐** — 《Merry Christmas, Mr. Lawrence》主题旋律（`assets/theme.mp3`）

## 特点

- **纯静态、单文件**：所有 CSS / JS 内联在 `index.html` 中，不需要构建工具、无后端依赖
- **相对路径资源**：`file://` 直接打开和线上部署都能正常工作
- **响应式**：桌面与移动端自适应

## 目录结构

```
.
├── index.html              # 单文件页面（内联 CSS / JS）
├── _headers                # Cloudflare Pages 响应头
├── robots.txt              # 允许搜索引擎抓取
├── DEPLOY-CLOUDFLARE.md    # Cloudflare Pages 部署手册
└── assets/
    ├── sakamoto-piano.jpg  # 坂本龙一照片（CC BY-SA 2.0）
    ├── theme.mp3           # 主题旋律（约 8.5MB）
    └── og-cover.png        # 社交分享封面（1200×630）
```

## 本地预览

直接用浏览器打开 `index.html` 即可。

## 部署

纯静态站点，任意静态托管均可：

- **Cloudflare Pages**：`Workers & Pages → Create → Pages → Upload assets`，上传本目录（详见 [DEPLOY-CLOUDFLARE.md](DEPLOY-CLOUDFLARE.md)）
- **GitHub Pages**：仓库 `Settings → Pages → Source` 选择 `main` 分支根目录

> 部署后，可把 `index.html` 中 OG / Twitter 元信息里的 `https://merry-christmas-lawrence.pages.dev` 替换为实际访问域名。

## 致谢与说明

- 电影与配乐：《Merry Christmas, Mr. Lawrence》(1983)，配乐 坂本龙一（Ryuichi Sakamoto, 1952–2023）
- 人物照片：`assets/sakamoto-piano.jpg`（CC BY-SA 2.0）
- 本页为非商业性质的粉丝致敬作品，与官方无关联；如涉版权问题请联系删除
