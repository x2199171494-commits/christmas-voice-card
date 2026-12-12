# Christmas Voice Card — Merry Shipmas 方案 A

一句话：输入一句圣诞祝福，生成一张会朗读祝福的圣诞贺卡，链接可直接分享给收卡人打开。

## 当前状态（2026-12-12 v1.1，可直接部署）

- `index.html` 单文件、无依赖：收卡人/祝福/署名输入、3 种卡面风格、实时预览、3 条一键祝福模板、字数计数。
- 朗读：浏览器 speechSynthesis 兜底（中英文自动切换并匹配音色），保证任何人打开就能用。
- 分享：祝福编码进 URL hash，复制链接即可发给收卡人，无需后端、无需登录；收卡人打开进入收卡模式（只见贺卡+大号朗读按钮，可一键自己做一张）。
- 已实测（2026-12-12 下午）：JS 语法检查通过、中文祝福 hash 往返一致、本地 HTTP 200。进展日志与 Day 1 英文进展帖草稿见 `PROGRESS.md`。
- 部署推荐：GitHub Pages（免费、无卡、链接在 12-20 截止后仍有效，提交记录本身佐证进展幅度；用户有 hdwy001 公开仓库，但当前连接的 OAuth 身份是 x2199171494-commits、用哪个账号建仓需用户定）；备选 Cloudflare Pages / Netlify（均需用户账号授权）。未经用户确认不对外发布。
- 页面文案为英文（面向真实外部用户与评委），并明示 v1 的 AI 插画/克隆音色为下一步接入点，引导测试者反馈优先级——对应 Feedback 2/2/1 门槛与「进展幅度 40 分」的版本叙事。

## 下一步接入（按顺序）

1. **公开链接**：部署 index.html 到免费静态托管（需用户确认托管账号/方式），拿到可打开的 public URL——提交与收反馈的前提。
2. **AI 插画**：接现有 Colab 生图 API（SDXL，X-API-Key；隧道地址每次重启变化）。重启 Colab 若需用户在笔记本里点一下，提前说明；不开通任何付费 GPU。前端预留：生成图替换内置雪景场景，失败时回退内置场景。
3. **克隆音色**：接本地 GPT-SoVITS 大肥鱼音色（~/workspace/gpt-sovits-voice/run_infer.py，单句约 90–100 秒含模型加载，只能异步）。公开部署时需一个能跑推理的后端或预生成示例音频；在此之前保留浏览器语音兜底，并在页面上如实标注。
4. **Feedback 2/2/1**：上线后在 app 内用 tester link 测 2 个其他项目各满 2 分钟并写具体笔记；邀请 2 位 builder 测本项目收笔记；按反馈发布 1 次修改并说明改了什么。
5. **真实用户（20 分）**：把分享链接发给活动外的人（家人朋友），收卡打开即算真实使用；记录使用人数备提交说明。

## 提交文案草稿（Open build）

- Title: Christmas Voice Card
- One-liner: Write one blessing; send a Christmas card that reads it aloud.
- Starting point: Existing personal tools (a Colab SDXL image API and a local GPT-SoVITS voice) that had never been combined into a public product.
- What shipped this week: A public card maker with live preview, shareable links, and spoken blessings; AI illustration and cloned voice wired in during the week (update per actual progress).
- Feedback change: (fill after 2/2/1)

## 规则要点（官方 rules，2026-12-12 核）

- app 2026-12-12 03:00 UTC 开放；提交截止 2026-12-20 07:59 UTC（北京时间 12-20 15:59）。
- 主挑战三选一：Fetch.ai / Linq / Open build（本项目）；可选 Power-Up：Shelled AI / Nebius。提交截止前可切换挑战。
- 评分 100：进展幅度 40（同分决胜项）、工作可用 20、真实外部用户 20（peer tester 不算）、记忆点/工艺 20。
- Feedback 2/2/1 门槛：给 2 个项目各测满 2 分钟写具体笔记、收到 2 条笔记、按反馈发布 1 次修改；过了才开 Submit。
- 项目须有公开可打开链接（无密码墙）；每人最多 3 个项目，队伍 1–2 人。
- 官方奖池（$10,000）未提 $100 OpenAI API 额度；Open build 为象征性 $5 coffee，另可争 People's Choice $500 / Community Cup $800 / Judge's Prize $500。
