# 部署手册 · Cloudflare Pages

《Merry Christmas, Mr. Lawrence》互动纪念页是**纯静态单文件项目**：不需要构建、不需要 `package.json`、不需要任何 Cloudflare Functions / Workers，把整个文件夹原样托管即可。

```
project/                      ← 发布目录（线上已部署：https://merry-christmas-lawrence.pages.dev/）
├── index.html                # 单文件页面（内联 CSS/JS，约 4200 行）
├── _headers                  # Cloudflare Pages 响应头（无扩展名，根目录）
├── robots.txt                # 允许搜索引擎抓取
├── DEPLOY-CLOUDFLARE.md      # 本手册
└── assets/
    ├── sakamoto-piano.jpg    # 坂本龙一照片（CC BY-SA 2.0）
    ├── theme.mp3             # 背景音乐 / 首屏「播放主题旋律」（约 8.5MB，页面实际引用）
    └── og-cover.png          # 社交分享封面 1200×630（已生成，og:image 指向它）
```

> 说明：`WorkBuddy-AI-*.md` 提示词文档、`.workbuddy-ai/`、`promo/` 是项目资料，**上传时可以不带**。
> `assets/theme.flac`（约 60MB 的原曲源文件）超过 Cloudflare Pages **单文件 25MB 上限**，页面也不再引用它——**发布目录里请勿包含 theme.flac**，否则直接上传/部署会报错。

---

## 一、部署前准备

1. **生成 OG 分享封面**（建议做，社交平台转发才有预览大图）
   - 本地打开 `index.html?make=og`（或部署后访问 `https://<项目名>.pages.dev/?make=og`）。
   - 点击「下载 og-cover.png」，得到 `og-cover.png`。
   - 把它放进 `assets/` 目录，与 `sakamoto-piano.jpg` 同级。
   - 缺失时页面与 OG 标签都不会报错，只是分享预览没有图。
2. **确认 `assets/sakamoto-piano.jpg` 存在**（照片缺失时页面会自动显示内置的钢琴家剪影 SVG 回退）。
3. `assets/theme.mp3` 是首屏「播放主题旋律」与背景音乐用的原曲（约 8.5MB）；缺失时该按钮无声音，其余功能不受影响。
4. 所有资源均使用**相对路径**（`assets/...`），不要改成以 `/` 开头的绝对路径，这样在 `file://` 本地打开和 `https://xxx.pages.dev/` 都能正常工作。

---

## 二、方式一（最简单）：Cloudflare Dashboard 直接上传

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)。
2. 左侧进入 **Workers & Pages** → **Create** → 选择 **Pages** → **Upload assets**（Direct Upload）。
3. 项目名建议填：`merry-christmas-lawrence`（会成为默认域名前缀）。
4. 把**包含 `index.html` 的整个文件夹**拖进上传区域（或点击选择文件夹）。
5. 点击 **Deploy**，等待几十秒。
6. 得到访问地址：`https://merry-christmas-lawrence.pages.dev`（以你实际项目名为准）。

后续更新：进入该项目 → **Create new deployment** → 重新拖入整个文件夹即可。

---

## 三、方式二（命令行）：Wrangler

在项目根目录（与 `index.html` 同级）执行：

```bash
# 首次需要登录（会打开浏览器授权）
npx wrangler login

# 部署（首次会自动创建 Pages 项目）
npx wrangler pages deploy . --project-name=merry-christmas-lawrence
```

- 部署完成后终端会输出 `https://<hash>.merry-christmas-lawrence.pages.dev` 与正式地址 `https://merry-christmas-lawrence.pages.dev`。
- 之后每次更新内容，重新执行 `npx wrangler pages deploy . --project-name=merry-christmas-lawrence` 即可。
- 若只想上传必要文件，可先清理目录，只保留 `index.html`、`_headers`、`robots.txt`、`DEPLOY-CLOUDFLARE.md`、`assets/`。

---

## 四、方式三（Git 集成）：连接 GitHub 自动部署

1. 把项目推送到 GitHub 仓库（公开或私有均可）。
2. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git** → 选择该仓库。
3. 构建设置：
   - **Framework preset**：`None`
   - **Build command**：留空
   - **Build output directory**：`/`（或 `.`）
4. 点击 **Save and Deploy**。之后每次 `git push` 都会自动重新部署。
5. 注意：发布目录只保留 `index.html`、`_headers`、`robots.txt`、`DEPLOY-CLOUDFLARE.md` 与 `assets/{sakamoto-piano.jpg, theme.mp3, og-cover.png}`；`assets/theme.flac`（60MB）超过 Pages 单文件 25MB 限制，**不要上传**。Git 仓库同理建议忽略它。

---

## 五、OG 分享地址（已配置为正式域名）

`index.html` 的 `<head>` 中三处 OG / Twitter 地址**已指向正式域名**，无需再改：

```
https://merry-christmas-lawrence.pages.dev/assets/og-cover.png   ← og:image
https://merry-christmas-lawrence.pages.dev/                      ← og:url
https://merry-christmas-lawrence.pages.dev/assets/og-cover.png   ← twitter:image
```

`assets/og-cover.png`（1200×630）已生成并随站点上线。**只有在改用自定义域名时**才需要把上面三处（以及 `index.html` 第 10 行注释）里的 `https://merry-christmas-lawrence.pages.dev` 全部替换为新域名并重新部署。可用浏览器查看源代码确认三处 `meta`，再用微信/Telegram/Discord 等发送链接检查预览卡片（社交平台有缓存，必要时加参数重抓或等待过期）。

> `og:url` 使用域名根地址即可；页面参数（`?egg=`、`?card=1`、`?make=og`、`?lang=`）都是纯前端 URL 查询参数，Cloudflare Pages 会正常返回同一个 `index.html`，不需要任何服务端重写规则。

---

## 六、可选：绑定自定义域名

1. 域名需已托管在 Cloudflare（或把 DNS 接入 Cloudflare）。
2. Pages 项目 → **Custom domains** → **Set up a custom domain** → 输入子域名（如 `mcml.example.com`）→ 按提示添加 CNAME 记录。
3. 证书由 Cloudflare 自动签发（HTTPS 强制开启）。
4. 记得把第五节的 OG 地址改为自定义域名并重新部署。

---

## 七、部署后自测清单

| 地址 | 预期 |
| --- | --- |
| `https://<域名>/` | 正常首页：雪夜首屏、钢琴、贺卡、致敬、页脚 |
| `https://<域名>/?make=og` | 打开分享封面生成器（不加载正常页面），可下载 `og-cover.png` |
| `https://<域名>/?egg=xmas&lang=en` | 圣诞彩蛋 + 英文界面（当前真实日期为 12/25 时，不带 `egg` 也会触发圣诞彩蛋；用 `?egg=off` 查看普通页面） |
| `https://<域名>/?egg=valentine` | 情人节：金雪 + 爱心粒子 |
| `https://<域名>/?egg=nye` | 跨年夜预览：10 秒倒计时 → 3 秒金色雪暴 → 自动切元旦文案 |
| `https://<域名>/?card=1&honor=Ms.&name=Lawrence&msg=Merry%20Christmas!&layout=vinyl&theme=red&lang=en` | 跳过信封直接进入编辑器，版式=黑胶、配色=圣诞红、语言=英文、文案回填、顶部欢迎横幅、无自动播放 |
| `https://<域名>/robots.txt` | 返回 `User-agent: *` / `Allow: /` |
| `https://<域名>/assets/og-cover.png` | 返回 1200×630 PNG（放入后） |

响应头可在浏览器 DevTools → Network 里检查 `index.html` 是否带 `X-Content-Type-Options: nosniff`、`Referrer-Policy`、`X-Frame-Options`、`Permissions-Policy`；`assets/*` 是否带 `Cache-Control: public, max-age=604800, stale-while-revalidate=86400`。

---

## 八、第三方依赖说明（均为浏览器端请求，无需 Cloudflare 配置）

| 依赖 | 用途 | 失败时的表现 |
| --- | --- | --- |
| Google Fonts（`fonts.googleapis.com` / `fonts.gstatic.com`） | Playfair Display、Noto Serif/Sans SC/JP | 回退到系统衬线/无衬线字体，排版不乱 |
| `abacus.jasoncameron.dev`（Abacus 公共计数器） | 全球点烛计数 | 静默降级为本地文案「点亮一盏烛光，愿旋律长存」，不弹错、不报错 |
| `cdn.jsdelivr.net`（`qrcode-generator@1.4.4`） | 生成贺卡分享二维码 | 自动隐藏「二维码」按钮，复制链接 / 分享… / 保存贺卡不受影响 |
| `assets/sakamoto-piano.jpg` | 首屏与横幅照片 | 自动显示内置钢琴家剪影 SVG |

- 以上全部是 **HTTPS** 请求；全站 HTTPS 下 `navigator.clipboard`、`navigator.share`、`navigator.vibrate`、Web Audio 均可正常使用（本地 `file://` 打开时剪贴板会走 `execCommand` 兜底，Web Share 与震动可能不可用）。
- 关于全球烛光计数（Abacus 公共计数器，免注册、免 API Key）：
  - 之前用的 CounterAPI v1 已于 2026-08 下线（返回 410）、v2 需要 Workspace + 令牌且当时返回 404，因此改用 Abacus：`GET https://abacus.jasoncameron.dev/get/{namespace}/{key}` 只读，`GET …/hit/{namespace}/{key}` 原子 +1 并返回最新值 `{"value":N}`。
  - `index.html` 中 `CANDLE_COUNTER` 配置：`namespace = ryuichi-tribute-mcml`、`key = candles`，对应 `readUrl` / `upUrl` 两条地址。想换一个独立计数器时，把 `namespace` 或 `key` 改成别的英文小写名即可（新计数器在第一次 `/hit` 时自动创建）。
  - 注意：计数器不存在时 `/get` 会返回 404，页面按降级文案「点亮一盏烛光，愿旋律长存」展示，属正常现象；第一位访客点亮蜡烛（`/hit`）后计数器即创建，之后所有人打开都能看到 `🕯 全球已有 N 盏烛光被点亮`。同一会话内反复吹熄/点亮只 +1 一次。
  - 自测：浏览器直接打开 `https://abacus.jasoncameron.dev/get/ryuichi-tribute-mcml/candles`，返回 `{"value":N}` 即正常；若打开 `/hit/...` 会让计数 +1（测试用一次即可）。
  - 想把计数归零：Abacus 不支持重置，把 `key` 改成新名字（如 `candles-2`）即可从 0 重新开始；或在 `CANDLE_COUNTER.enabled` 设为 `false` 完全停用联网计数。
- `_headers` 里**没有设置 Content-Security-Policy**：页面使用内联样式与脚本，CSP 会拦截它们；其余安全响应头已按推荐值配置。
- 本项目**不包含**任何 Cloudflare Functions / Workers 代码，纯静态托管即可。

---

## 八·五、移动端轻量音色（自动启用）

触屏 / 小屏设备会自动切换到「轻量音色」，保护手机小扬声器、避免破音与低频浑浊；桌面键鼠环境保持原音色不变。判定在页面加载时完成一次（`AudioEngine.light`，可在控制台 `__mcml.lightAudio` 查看）：

- 强制开关：`?audio=light` 强制开启、`?audio=full` 强制关闭（桌面 DevTools 可直接对比试听）。
- 自动判定（任一命中即开启）：`(pointer: coarse)` 触屏；屏幕短边 `< 768px`；UA 匹配 `Android|iPhone|iPad|iPod|Mobile`。

| 参数 | 标准模式 | 轻量模式 |
| --- | --- | --- |
| master 总增益 | 0.95 | 0.66 |
| 干声 / 混响湿声（钢琴·八音盒·弦乐） | 0.88 / 0.26·0.34·0.42 | 0.80 / 0.16·0.20·0.24 |
| 卷积混响 IR 时长 | 2.4s | 1.1s |
| 低架 190Hz / 峰值 300Hz | +2.2dB / +1.8dB | 0dB / 0dB |
| 高通 | 15Hz（等效直通） | 130Hz（Q 0.7） |
| 压缩器 | 阈值 −12dB、比率 2.5、起始 8ms、释放 250ms | 阈值 −18dB、比率 3.2、起始 6ms、释放 220ms |
| 后级软限幅（WaveShaper tanh，2x 过采样） | k=1.0（峰值上限 ≈0.76） | k=1.15（峰值上限 ≈0.82） |
| 钢琴分音 | 主体 2 路 + 亮度层 2 路 + 击弦噪声；主体泛音 1–6 次 | 仅主体 2 路（无亮度层、无击弦噪声）；主体泛音 1–4 次；延音最短时长 ×0.7 |
| 八音盒分音 | 1x / 2x / 4x / 6.02x | 1x / 2x / 4x（去掉 6.02x） |
| 弦乐分音 | 锯齿 + 三角 + 2x 正弦，释放 0.9s | 锯齿 + 三角（去掉 2x 正弦），释放 0.65s |
| 伴奏低音区 | 原调（最低 E2 82Hz） | 低于 C3（MIDI 48）的伴奏音整体 +12 半音（E2→E3 等） |
| BGM 原曲音量 | 0.82 | 0.70 |

## 九、常见问题

- **上传后 404？** 确认拖入的文件夹根层就有 `index.html`，而不是多套了一层文件夹。
- **`?make=og` 下载的封面里照片显示为剪影占位？** 用 `file://` 打开时浏览器会禁止读取本地图片像素（画布被污染），生成器会自动改用剪影占位；请通过 `http(s)://`（本地起一个静态服务器或部署后）访问 `?make=og` 再下载，照片会正常以冷蓝调出现在右侧拱形画框里。
- **分享到社交平台没有预览图？** 检查第五节三处地址是否已替换为真实域名、`assets/og-cover.png` 是否已上传；部分平台有缓存，可加参数重新抓取或等待缓存过期。
- **更新了页面但访客看到旧版？** `index.html` 未被 `_headers` 缓存（只有 `/assets/*` 缓存 7 天），让访客强刷即可；替换 `assets/` 下的同名图片/音频时，建议改名或在 Cloudflare 清理缓存（Caching → Purge Everything）。
