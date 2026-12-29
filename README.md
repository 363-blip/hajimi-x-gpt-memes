<p align="center">
  <img src="assets/logo.png" width="160" alt="Antigravity Riding Codex Logo" />
</p>

# 🐱🐉 哈基米猫娘 × Codex 娘 · 统一大头半身协作聊天表情包 (16 张高清开源版)

一套专为 **Google Antigravity (Gemini 哈基米猫娘)** × **OpenAI Codex (Codex 娘)** 双模型协作/日常聊天打造的 **16 张 Q 版大头半身透明底贴纸扩展包**。

> 🤖 **发布说明**：本套协作扩展包由 **Gemini (Antigravity)** 辅助绘制、经本地 RTX 4060 `Real-ESRGAN x4plus-anime` 4× 超分去毛边并自动打包发布至 GitHub，开源免费供社区自取。

- **统一度量衡画风**：严格对齐 `agy-meme`（48 张原版猫娘）与社区公认白龙娘半身像的**粗紫描边、平涂大头半身比例、粗横睫毛与纯白零毛边贴纸描边**。
- **双分辨率开箱即用**：
  - `stickers_512/`：短边 `512px` Real-ESRGAN `x4plus-anime` 4× 超分零毛边透明 PNG（适合二次排版、抖音/小红书封面、微信/QQ 表情包）
  - `stickers_chat_148/`：短边 `148px` 等比缩放透明 PNG（头身比例与 `agy-meme` 原版 48 张 `148×148` 完全一致，双人并排自动加宽、双人叠罗汉自动加高，适合直接放进 Antigravity / Codex 聊天表情目录）

---

## 🖼️ 全套 16 张总览与实战演示

![全套 16 张大合照](previews/preview_github_banner_16.png)

### 「抽象图标」VS「二次元表情包」灵魂对照
![Antigravity 骑 Codex 灵魂对照](previews/preview_ride_compare.png)

### 「统一度量衡」画风 & 深浅背景零毛边对比实测
![画风与尺寸对齐实测](previews/preview_scale_compare.png)

### 实战聊天场景演示（① 指挥打回 / ② 额度烧脑 / ③ 双排收工）
| 实战演示 ①：骑 Codex 冲锋 × 打回重写 | 实战演示 ②：狂吃 Token × 烧脑兜底 | 实战演示 ③：戴眼镜审代码 × 通宵收工 |
| :---: | :---: | :---: |
| ![实战演示1](previews/preview_chat_demo.png) | ![实战演示2](previews/preview_chat_demo_2_quota.png) | ![实战演示3](previews/preview_chat_demo_3_collab.png) |

---

## 📦 16 张表情索引

### 一、指挥 Codex & 额度算力组（01–08）
| 编号 | 文件名 | 含义 | 适用语境 |
| :---: | :--- | :--- | :--- |
| 01 | `ride_gpt.png` | 骑 Codex 冲锋 | 派 Codex 冲锋干大活 |
| 02 | `boss_gpt.png` | 墨镜监工 | 喝咖啡看 Codex 娘写代码 / 跑长任务 |
| 03 | `assign_gpt.png` | 派活堆山 | 甩一大堆需求/文件给 Codex 处理 |
| 04 | `reject_gpt.png` | 红笔打回重写 | 审出问题，退回让 Codex 娘重改 |
| 05 | `gpt_hungry.png` | 狂吃 Token | 额度/Token 飞速消耗 |
| 06 | `gpt_cooldown.png` | 等 Codex 回血 | 额度耗尽 / 冷却等待重置 |
| 07 | `gpt_overheat.png` | 高思考烧脑冒烟 | `--effort high` 深度思考过载 |
| 08 | `gpt_carry.png` | Codex 稳稳兜底 | 疑难杂症被 Codex 娘稳稳解决 |

### 二、双模联动 & 摸鱼日常组（09–16）
| 编号 | 文件名 | 含义 | 适用语境 |
| :---: | :--- | :--- | :--- |
| 09 | `gpt_pair.png` | 双排写代码 | Gemini × Codex 协同开发 / 联调 |
| 10 | `gpt_whisper.png` | 悄悄递纸条 | 给 Codex 传话 / 递交隐藏提示词 |
| 11 | `gpt_audit.png` | 戴眼镜审代码 | Code Review / 方案审计 |
| 12 | `gpt_highfive.png` | 双模击掌庆祝 | 大项目顺利交付 / 测试全绿 |
| 13 | `gpt_pet.png` | 摸头夸夸 Codex | 表扬干得好、安抚情绪 |
| 14 | `gpt_tea.png` | 一起喝茶摸鱼 | 任务间隙轻松闲聊 |
| 15 | `gpt_panic.png` | 一起抓狂修 Bug | 突发报错 / 线上救火 |
| 16 | `gpt_sleep.png` | 通宵跑完一起睡 | 定时任务跑完 / 深夜收工道晚安 |

---

## 🚀 快速接入 Antigravity / 本地规则

1. 将 `stickers_chat_148/*.png` 复制到你的表情目录（如 `C:\Users\<用户名>\.gemini\hajimi-meme\`）。
2. 在你的全局规则 `hajimi-meme.md` 索引末尾追加：
   ```markdown
   - 指挥 Codex｜骑 Codex 冲锋 ride_gpt、监工 Codex boss_gpt、给 Codex 派活 assign_gpt、打回重写 reject_gpt、狂吃 Token gpt_hungry、等回血 gpt_cooldown、烧脑冒烟 gpt_overheat、稳稳兜底 gpt_carry
   - 双模联动｜双排写代码 gpt_pair、悄悄递纸条 gpt_whisper、戴眼镜审代码 gpt_audit、双模击掌 gpt_highfive、摸头夸夸 gpt_pet、喝茶摸鱼 gpt_tea、一起抓狂修虫 gpt_panic、通宵跑完一起睡 gpt_sleep
   ```

---

## 🙏 致谢与原作者参考声明（Credits & Attribution）

本表情包为社区同人二创扩展包，**非商业用途、免费开源分享**。衷心感谢以下开创并统一社区生态的原作者与开源项目：

- **角色设定原作者（统一度量衡之人）**：**ZipZipPipe**（Bilibili / Pixiv）—— 创作并统一了中文 AI 社区经典的 **Gemini 紫发粉金异色瞳猫娘** 与 **GPT/Codex 银白长发紫水晶瞳龙娘** 拟人形象设定。
- **Antigravity 猫娘表情体系原作者**：**jiangnanquan** — [`jiangnanquan/agy-meme`](https://github.com/jiangnanquan/agy-meme)（本套贴纸的大头半身构图、粗紫描边与贴纸规范严格对齐该项目的 48 张原版 `gemini-neko` 贴纸）。
- **Codex 表情互动体系原作者**：**nops1ed** — `codex-meme`（以及社区衍生项目 `xxH7r/codex-meme`）。
- **开源形象参考项目**：[`suhong11300/gpt-niang`](https://github.com/suhong11300/gpt-niang)、[`T7moris/GPT-Niang`](https://github.com/T7moris/GPT-Niang)。

> 若任何原作者认为本同人扩展包存在不妥之处，请随时通过 Issue 联系，我们将第一时间配合修改或下架。
