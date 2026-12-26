# Awesome-Love-Code · Web/018 本地可编辑版（谢雯同学 · 带预加载进度条）

来源：https://github.com/sun0225SUN/Awesome-Love-Code/tree/main/Web/018

纯静态项目（HTML + CSS + 原生 JS），无构建步骤。原始 48 个文件已全部下载；首页已去除百度快照、改为直接进入点阵动画，并加上了「全资源预加载进度条」。

## 当前访问地址

**http://127.0.0.1:5220/**（后台运行中，PID 见 [`.server.pid`](.server.pid)，当前 `7236`）

- 根路径 `/` → 资源加载进度条 → 点阵动画页（`index.html`）。
- `/show.html` → 0 秒跳转到 `/index.html`，仅保留给旧链接兼容。
- `/result.html` → 表白结果页；也可直接访问 http://127.0.0.1:5220/result.html

## 现在的流程

1. **打开 http://127.0.0.1:5220/** —— 先显示全屏进度条「正在把全部心意下载好…」：预下载首页和结果页实际用到的全部 25 项本地资源（含 9.8 MB 的 `bgMusic.mp3`、全部图片、CSS、JS、结果页 HTML），按真实字节比例显示 `0%–100%`。**全部下载完成前不会启动动画**；全部完成后进度条淡出，才调用 `S.init()` 打开页面。下载失败会重试 3 次，仍失败则停在进度条并提示，不会带着缺图缺音乐打开。
2. **点阵动画** —— 开局先显示点阵倒计时 `3 → 2 → 1`（约 3 秒），随后 `谢雯同学 → Nice → to → Meet → You`（每个词约 2 秒），结尾再走一次 `3 → 2 → 1` 后自动跳转 `result.html`。全程显示圆形头像与计时。
3. **结果页 `result.html`** —— 仿搜索结果的 11 条情话、飘落樱花（`sakura.js`）、鼠标粒子拖尾（`cursor-effect.js`）、循环背景音乐（`bgMusic.mp3`）。页内所有 `<a>` 被拦截，点击任意链接会播音乐并弹出 `loveWords` 中随机一句情话。若浏览器拦截自动播放，点任意链接即可触发音乐。

> 实测（Edge 无头浏览器，限速 2 MB/s）：1.4 秒时进度条显示 16%、`body--ready` 仍为 false；7.7 秒全部资源就绪后才开始动画；26.2 秒（动画约 18.5 秒后）到达 `result.html`，音乐播放中。所有预载资源在动画开始前均为 HTTP 200。

## 截图

![预加载进度条](preview-loader.png)

![开局倒计时](preview-show.png)

![结果页](preview-result.png)

## 之后要改哪里

| 想改什么 | 文件与位置 | 说明 |
| --- | --- | --- |
| 预加载资源清单 | `index.html` **L753–L779** | `var resources = [...]`，首页与结果页用到的本地文件都列在这里。**如果新增了不同文件名的图片/音频/脚本，必须同时加进这个数组**，否则进度条不会等它下载；同名覆盖已有文件则无需改清单 |
| 进度条最短展示时间 | `index.html` **L792** | `var MIN_SHOW_MS = 900;`（毫秒），本地下载太快时至少让进度条停留 0.9 秒 |
| 进度条样式/文案 | `index.html` **L105–L160** CSS、**L170–L177** HTML | `#site-loader`、`#loader-fill` 等；标题文案在 `.loader-title` |
| 切换动画的等待时间 | `index.html` **L873–L880** | 进度 100% 后先加 `loader-done` 淡出，650ms 后调用 `S.init()`，1400ms 后移除进度条元素 |
| 开局倒计时 | `index.html` **L216–L222** | `S.UI.simulate("#countdown 3");` 负责开局点阵 `3 → 2 → 1`；`setTimeout(..., 3200)` 的 `3200` 是倒计时结束后等待多久开始文字（毫秒）。结尾的倒计时写在文字序列里，两处独立 |
| 点阵里显示的名字/句子 | `index.html` **L221** | `S.UI.simulate("谢雯同学\|\|Nice\|to\|Meet\|You\|#countdown 3\|#time");` 把 `谢雯同学` 改成目标名字；英文词逐个替换，`\|` 分隔每个动画项，每项约 2 秒 |
| 计时起点 | `index.html` **L190** | `BirthDay = new Date("2026-12-22T13:13:00");//这个日期是可以修改的`，当前从 **2026 年 12 月 22 日 13:13:00**（本地时间）起算到现在，每秒刷新 |
| 「We fell in love」文案与颜色 | `index.html` **L182–L186** | 文字在 `<p class="text">`，颜色 `#ed3073` |
| 首页头像 | `index.html` **L179** 引用的 `images/avatar.jpg` | 当前头像来自 `D:\123\5\123.jpg`；换图可覆盖 `images/avatar.jpg`（同名，无需改进度清单）；尺寸/圆角在 L52–L63 的 `img#logo` |
| 结果页心形头像 / 缩略图 | `result.html` **L716** 引用的 `images/lover.jpg` | 当前该文件也已是新头像；同名覆盖即可 |
| 首页背景渐变色 | `index.html` **L33–L37**（进度条渐变在 L112–L113） | 当前由浅青绿渐变到蓝 |
| 结果页随机弹窗情话 | `result.html` **L1296–L1308** 的 `let loveWords = [...]` | 11 条字符串；点击链接时随机弹一条 |
| 结果页「我喜欢你」三行情话 | `result.html` **L933–L935** | 每句一个 `<br>`，一排一句，带中文引号 |
| 结果页标签 | `result.html` **L936–L975** | 19 个 `<a class="c-gap-right-small op-se-listen-recommend">`，每个两行，`title` 和链接文字要同步改；`white-space:nowrap` 保证词不被拆行 |
| 结果页数量文案 | `result.html` **L877** | `百度为您找到相关结果为1314520个` |
| 「春风十里不如你」三行情话 | `result.html` **L1030–L1032** | 每句一个 `<br>`，一排一句；当前是「见山是山…／世间的花都开过…／这世界很大…」 |
| 背景音乐 | `bgMusic.mp3`；`result.html` **L1289–L1291** | 同名替换即可，已在预加载清单中；换格式需改 `<source src>` 并更新清单 |
| 点了链接弹随机情话 / 播音乐 | `result.html` **L1313–L1316** | `document.getElementById("music").play(); alert(loveWords[...])` |
| 樱花 / 鼠标粒子 | `sakura.js` / `cursor-effect.js`；`result.html` **L1294 / L1319** | 独立脚本，已在预加载清单中 |
| 结果页样式 | `result.css`（约 168 KB） | 仿搜索结果页样式；文件大且压缩过，建议先搜索关键词再改 |
| 最终页标题 | `result.html` 顶部 `<title> 我爱你 ❤️` | 首页标题是 `I Love You ❤️` |

改完保存后刷新浏览器即可，无需重新构建。本地服务器对 HTML 返回 `Cache-Control: no-cache`，对图片/脚本/音乐返回 `public, max-age=60`；改静态资源后如果 60 秒内没生效，按 `Ctrl+F5` 强制刷新。

## 个性化改动记录

- **名字**：点阵开头由「小孙同学」改为「谢雯同学」（`index.html` L221）；结果页第一条标题同步改为「谢雯同学」（`result.html` L886）。
- **头像**：首页圆形头像改为 `D:\123\5\123.jpg` → 已复制为 `images/avatar.jpg`（81,246 字节，1080×1080），`index.html` L179 引用；结果页引用的 `images/lover.jpg` 当前也为同一张新头像。
- **计时**：起点从 `1/20/2018 00:00:00` 改为 `2026-12-22T13:13:00`，页面下方实时显示「该时刻 → 现在」已过去的天/时/分/秒。
- **开局倒计时**：点阵 `3 → 2 → 1` 放在 `S.init` 最前面，3.2 秒后开始文字序列；结尾原有的 `3 → 2 → 1` 再进入 `result.html` 保留。
- **结果页「我喜欢你」条目**：三行情话改为「你眼里有春和秋，胜过我见过的一切山川流。」「我的喜欢写在风里，从此整个世界都是你。」「有你的将来才叫余生，其他的，只是以后。」；标签改为 19 个：可爱、鲜活、幽默、古灵精怪、机灵、嘴硬心软、感性、有同理心、气氛担当、开心果、坦率、直白、真诚、勇敢、认真、细心、通透、聪明、最强中单；结果数量改为「百度为您找到相关结果为1314520个」。
- **结果页「春风十里不如你」条目**：改为「见山是山，见水是水，唯独见了你，山河都失了颜色。」「世间的花都开过，没有一朵，比得上你眉眼的春天。」「这世界很大，后来才发现，有你的地方，才叫想去。」，保持 `c-abstract` + `<br>` 格式。
- **进度条**：`index.html` 增加全屏 `#site-loader` 进度条与 `preloadAllResources()`，全部资源 200 下载完成后才 `S.init()`。

## 入口与离线化说明

- 删除原百度首页快照 `index.html`（417,783 字节）；原 `show.html` 点阵动画页改名为 `index.html` 作为首页，`show.html` 保留为 0 秒跳转页。
- 远程 jQuery 改为本地 `./js/jquery-1-edb203c114.10.2.js`；`result.html`、首页 favicon 指向本地 `favicon.ico`。
- 结果页实际会请求的 3 张百度外链图片已下载到 `images/ext/` 并改写引用：
  - `baike-logo-small.png`（原 `baikebcs.bdimg.com/.../logo-small.png`）
  - `bk-poster.jpg`（原 `bkimg.cdn.bcebos.com/...` 视频封面）
  - `icons_441e82f.png`（`result.css` 内 2 处百度 CDN 图标）
- 实测改写后首屏与结果页不再发出任何外链资源请求（`result.html` 内仍保留少量指向百度的超链接，但全部被点击拦截，不会跳转）。
- `img/`、`js/` 中除 jQuery 外的文件与 `styles.css` 是原百度快照遗留资源，当前页面不引用，可删可留；为保证可追溯暂时保留，**不会**被预加载，也不会影响进度条。

## 目录

```
love018/
├─ index.html          进度条 + 点阵文字动画 + 开局/结尾倒计时 + 计时（原 show.html，900 行）
├─ show.html           0 秒跳转到 index.html 的兼容页
├─ result.html         表白结果页：情话数组、背景音乐、樱花、粒子（1331 行）
├─ result.css / styles.css        结果页样式 / 已无引用的遗留样式
├─ sakura.js / cursor-effect.js   樱花与鼠标特效
├─ bgMusic.mp3                   循环背景音乐（9.8 MB，预加载清单内）
├─ images/             15 个素材 + images/ext/ 3 个本地化外链图（共 18 个）
├─ img/  js/           原百度快照遗留图标与脚本（仅 js/jquery-1...js 仍被结果页使用）
├─ server.mjs          本地静态服务器（Node 原生 http，支持 HEAD/Range，预加载所需）
├─ start.cmd           启动并打开浏览器（已运行则只打开页面）
├─ stop.cmd            停止后台服务器
├─ open.cmd            只打开 http://127.0.0.1:5220/
├─ preview-loader.png / preview-show.png / preview-result.png   实测截图
└─ server.log / server.err.log / .server.pid   当前服务日志与 PID
```

## 本地命令

```powershell
cd D:\iwtgbttp\6ai\liao\love018
.\start.cmd   # 启动服务器并自动打开默认浏览器
.\stop.cmd    # 停止服务器
.\open.cmd    # 只重新打开页面
```

本机没有全局 node，`start.cmd` / `server.mjs` 使用自带运行时：
`D:\iwtgbttp\6ai\resources\runtime\primary-runtime\dependencies\node\bin\node.exe`。
端口写在 `server.mjs` 的 `PORT`（默认 `5220`，也可用环境变量 `PORT` 覆盖），只监听 `127.0.0.1`。

## 发布到 GitHub Pages（待提供 Token）

这是纯静态站点，可直接原样发布到公开仓库的 `main` 分支根目录，访问地址为
`https://<GitHub用户名>.github.io/<仓库名>/`（如果仓库名就是 `<用户名>.github.io`，地址为 `https://<用户名>.github.io/`）。

发布时只需要上传运行所需文件：`index.html`、`show.html`、`result.html`、`result.css`、`sakura.js`、`cursor-effect.js`、`bgMusic.mp3`、`favicon.ico`、`images/`、`js/jquery-1-edb203c114.10.2.js`、`README.md` 和 `.nojekyll`；本地的 `server.mjs`、`*.cmd`、日志、截图不必上传。
