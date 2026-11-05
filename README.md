# 我的世界小游戏起源 EP05：跑酷的起源（已定稿）

《我的世界小游戏起源》第五期：我的世界里的跑酷（Parkour）是从哪来的。
和第四期空岛生存一样**边玩边讲历史**（第一人称实况跑一张跑酷图）；画面是 Three.js 现搭的方块世界，旁白、配乐、音效都由代码生成；
每一跳都按原版的移动规则逐 tick 模拟（`src/motion.js`；跑酷图和怎么跑在 `src/course.js`）。

| 文件 | 说明 |
|---|---|
| `ep05-parkour/out/ep05-parkour-1080p.mp4` | 成片，1080p 60 帧，2:05，39 MB |
| `ep05-parkour/out/cover.png`、`cover-4x3.png` | 封面（16:9、4:3） |
| `ep05-parkour/out/subtitles.srt` | 字幕 |
| `ep05-parkour/publish.md` | 发布物料：标题、简介、出处、章节、标签 |
| `ep05-parkour/facts.md` | 史实核查表（出处、置信度、能说 / 不能说） |
| `ep05-parkour/script.json` | 分镜旁白（24 句） |
| `tools/jumptest.mjs`、`tools/coursetest.mjs` | 跳跃手感、整条路线的模拟自检 |

- 制作进度、断点续做：[`ep05-parkour/PROGRESS.md`](ep05-parkour/PROGRESS.md)
- 用户的要求和避雷清单：[`FEEDBACK.md`](FEEDBACK.md)
- 前几期：起床战争 `z3363225414/xiaotian`，空岛战争 `z3363225414/sucai`，饥饿游戏 `z3363225414/jeyx`，空岛生存 `z3363225414/kdsc`
