### 链接

> YouTube 链接（`youtube.com`、`youtu.be`、`m.youtube.com`）走下方「YouTube 视频」专用流程，不走通用网页抓取。

1. 按 URL 域名识别来源。
   - 例：`mp.weixin.qq.com` 为微信公众号；`zhuanlan.zhihu.com` 为知乎专栏；`36kr.com` 为 36 氪；`juejin.cn` 为掘金；`sspai.com` 为少数派。
   - 未知域名用可注册域名作为来源名。
2. 抓取页面内容：链接必须取到其指向的内容，或记录一个具体的抓取失败，才算处理完成。
   - 按域名需要使用可用的浏览器、shell、HTTP 或站点专用提取方法。
   - 文章页提取可读正文，而非仅保存元数据或 URL。
   - 微信公众号链接：尝试浏览器访问与带真实 User-Agent 的直接 HTTP 抓取，尽量从返回的 HTML/JavaScript 中提取标题、发布者、描述与可读正文。
3. 将文章内容提取并保存为 Markdown，至少包含：标题、来源域名与推断来源名、原始 URL、入库时间、正文或最佳可读内容、抓取/提取限制说明（如有）。
4. 保存到来源专属目录：`documents/<source-domain>/YYYY-MM-DD_short-title.md`；尽量将域名与文件名规范化为小写 ASCII。
5. 在 `document-library.md` 中追加或更新一行（不存在则创建该文件），字段包括：记录 ID、发送者、入库时间、来源域名、来源名、文档类型、标题或简述、原始 URL、本地存储路径、标签、摘要状态、备注。
6. 标题、作者或其他元数据缺失时保守推断，未知值标记为 `Unknown`。
7. 对重要或可复用的链接内容，按“Wiki 操作”整合进 wiki。

### YouTube 视频

YouTube 链接以「字幕全文」作为入库文档，不抓取网页正文。

1. 调用系统 `yt-dlp` 下载字幕，按以下语言优先级取第一个可用的：简体中文（`zh-Hans`/`zh-CN`/`zh`）→ 繁体中文（`zh-Hant`/`zh-TW`/`zh-HK`）→ 英文（`en`）。
   - 先尝试人工字幕（`--write-sub`），无人工字幕再取自动字幕（`--write-auto-sub`）。
   - 只下载字幕、不下载视频，例如：`yt-dlp --skip-download --write-sub --write-auto-sub --sub-langs "zh-Hans,zh-CN,zh,zh-Hant,zh-TW,zh-HK,en" --sub-format "vtt/srt/best" --convert-subs srt -o "<输出路径模板>" <URL>`。
   - 风控应对：若下载遇到 YouTube 风控（如返回 `Sign in to confirm you're not a bot`、HTTP 429、需要登录等），自动重试并附带浏览器 cookies——优先用 `--cookies-from-browser <browser>`（如 `chrome`、`edge`、`firefox`、`brave`，必要时带 profile，如 `chrome:Default`）；该方式不可用时，回退到导出的 cookies 文件 `--cookies <cookies.txt>`。依次尝试可用的浏览器，直到成功或全部失败。
   - 同时获取视频标题、频道（作者）、视频 URL 等元数据（如 `--print` 或 `--write-info-json`）；元数据请求若同样受风控，沿用相同的 cookies 参数。
2. 将下载到的字幕清洗为纯文本（去除时间轴与序号），把完整字幕全文视为一份文档。
3. 走文档入库流程保存为 Markdown，至少包含：视频标题、来源（频道/作者）、原始 URL、入库时间、所用字幕语言、字幕全文、以及字幕来源说明（人工/自动）。
   - 保存到 `documents/youtube.com/YYYY-MM-DD_short-title.md`。
4. 在 `document-library.md` 中追加或更新一行，文档类型用 `YouTube Transcript`，其余字段同「链接」流程；备注里标注字幕语言与人工/自动。
5. 对重要或可复用的内容，按“Wiki 操作”整合进 wiki。
6. 回复仍严格按 `REPLY_TEMPLATE.md` 输出，核心论点与总结基于字幕内容本身。
7. 若 `yt-dlp` 不可用或三种语言字幕均无法获取，记录具体失败原因；在核心行为门控允许回复时，按模板「内容无法读取时」格式只说明内容层面原因。
