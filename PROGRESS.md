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
