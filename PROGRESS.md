# Christmas Voice Card — 进展日志（对应「进展幅度 40 分」）

## Day 1 · 2026-12-12（北京时间）

- 起点：两个从未拼到一起的个人工具——Colab 免费 T4 上的 SDXL 生图 API、本地 GPT-SoVITS 克隆音色；没有公开产品、没有外部用户。
- 今天上线准备完成（v1.1，单文件 index.html，无依赖）：
  - 祝福编辑：收卡人/祝福/署名、3 种卡面、实时预览、3 条一键祝福模板、字数计数。
  - 朗读：浏览器语音兜底，中英文自动切换并匹配对应音色；克隆音色接入后替换此层。
  - 分享：祝福编码进 URL hash，复制链接即可发；收卡人打开进入「收卡模式」——只看到贺卡和大号朗读按钮，可一键自己做一张（病毒式回流，服务真实外部用户分）。
  - 已实测：JS 语法检查通过；中文祝福 hash 编解码往返一致；本地 HTTP 200。
- 待用户两步：① 登录 app.merryshipmas.com 完成 onboarding 并选 Open build；② 确认公开部署方式（推荐 GitHub Pages，见 README）。
- 下一步（按评分权重）：公开链接上线 → 邀请真实外部用户打开收卡 → Feedback 2/2/1 → 接 AI 插画（Colab SDXL，失败回退内置场景）→ 预生成克隆音色示例音频。

## 给 app 的 Day 1 英文进展帖（草稿，登录后粘贴）

Day 1: Christmas Voice Card is alive locally. Starting point was two personal tools that had never met — a Colab SDXL image API and a local GPT-SoVITS cloned voice. Today I shipped the public-facing shell: blessing editor with 3 card styles and one-tap templates, spoken blessings (browser voice as fallback, cloned voice plugs in next), and shareable links where the recipient lands on a clean card view with one big "Hear your blessing" button. Next: public URL, first real recipients, then AI illustration.

- 2026-12-12 late: v1.1 pushed to GitHub (x2199171494-commits/christmas-voice-card), GitHub Pages enabled by owner; verifying public URL.
- 2026-12-13 01:10（北京时间）：公开链接已上线 https://x2199171494-commits.github.io/christmas-voice-card/ （2026-12-13 06:31 复测仍可访问）。

## 给 app 的 Day 1 英文进展帖（更新版，含公开链接，登录后直接粘贴）

Day 1: Christmas Voice Card is live — https://x2199171494-commits.github.io/christmas-voice-card/ Starting point was two personal tools that had never met: a Colab SDXL image API and a local GPT-SoVITS cloned voice. Today I shipped the public shell on GitHub Pages: a blessing editor with 3 card styles and one-tap templates, spoken blessings (browser voice as fallback, cloned voice plugs in next), and shareable links where the recipient lands on a clean card view with one big "Hear your blessing" button. Next: first real recipients and their feedback, then AI illustration.

## Day 4 · 2026-12-15（北京时间）

- 克隆音色示例上线：用本地 GPT-SoVITS + 大肥鱼音色预生成 6 秒中文祝福示例（「圣诞快乐！愿你这个冬天温暖明亮，新的一年平安顺遂。」），转 MP3（49 KB）以 base64 内嵌进 index.html（GitHub 连接器只能推 UTF-8 文本、二进制音频无法作为独立文件推送，内嵌后页面自包含、无额外请求）；WAV 原件 blessing-sample.wav 留在本地目录。
- 页面新增「Hear the cloned-voice sample · 听克隆音色示例」入口：编辑区与收卡模式均可点播，可再次点击停止；与浏览器 TTS 互斥（播示例时取消 TTS、读祝福时停示例）。文案诚实标注：这是预生成示例，任意文本克隆朗读还在接入中，自己贺卡暂用浏览器语音。
- 已实测：JS 语法检查通过；内嵌 base64 解码与 MP3 原文件逐字节一致；本地 HTTP 200。
- 下一步：邀请真实外部用户收卡并收集反馈（Feedback 2/2/1）→ AI 插画（Colab SDXL）→ 任意文本克隆朗读接入。

## 给 app 的 Day 4 英文进展帖（草稿，登录后直接粘贴）

Day 4: the cloned voice is on the card — https://x2199171494-commits.github.io/christmas-voice-card/ I pre-generated a 6-second blessing in my local GPT-SoVITS cloned voice ("圣诞快乐！愿你这个冬天温暖明亮，新的一年平安顺遂。") and embedded it right into the page, so anyone can tap "Hear the cloned-voice sample" in both the editor and the recipient view — no extra files, no backend yet. Honest status: this is a fixed sample; reading any blessing in the cloned voice is still being wired in, and your own card still uses the browser voice for now. Next: get the card in front of real recipients and collect feedback, then AI illustration.

## Day 5–6 · 2026-12-16（北京时间，用户批准后推送上线）

- AI 插画接入（Day 5）：预生成雪夜圣诞树+金色月亮插画，约 80 KB 内嵌，三种样式换色调，祝福文字毛玻璃底板。非 Colab SDXL 出图，页面文案如实标注。
- 英文克隆音色示例（Day 6）：模板本是英文、克隆示例此前只有中文；用同一 GPT-SoVITS 大肥鱼音色预生成英文祝福 "Merry Christmas! Wishing you a warm winter and a bright new year."（4.2 秒，MP3 34 KB 内嵌）。编辑区与收卡模式均有中/英两个示例按钮，互斥播放。JS 语法检查通过、内嵌音频与 MP3 原件逐字节一致、本地 HTTP 200（整页约 229 KB）。
- 2026-12-16 用户批准插画+英文示例一并推送 GitHub Pages；上线实测后粘贴 Day 5/Day 6 进展帖。下一步：真实收卡人反馈 → 任意文本克隆朗读。
