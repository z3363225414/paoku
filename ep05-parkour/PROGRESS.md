# EP05 跑酷 · 制作进度（断点续做用）

> 额度用完或中途停下时，下次打开会话（或定时任务唤醒时）先读这里，从“下一步”接着做。命令都在仓库根目录运行。
> 每完成一步：更新本文件 → 提交 → `git push origin main`。

## 目标

《我的世界小游戏起源》第五期：我的世界跑酷（Parkour）是从哪来的、怎么一路长成今天的样子。
形式和第四期空岛生存一样：**边跑一张跑酷图，边讲它的历史**（第一人称实况，每过一关讲一段）。
画面是 Three.js 现搭的方块世界，旁白、配乐、音效都由代码生成。流畅度第一：动作全部由 `src/motion.js` 逐 tick 模拟。

## 代码从哪来

- `tools/`、`ep05-parkour/src/`（含 `motion.js`）、`vendor/`、`assets/fonts/`、`assets/voice/` 从 EP04（`z3363225414/kdsc`，定稿提交 8f72ecc）复制。
- `src/scenes.js` 现在还是空岛生存的场景，**要整个换成跑酷**（空岛生存的版本留在 kdsc 里作参考）。
- 字体是按 EP04 的字裁剪的，定稿后要重新裁剪（`tools/subset_font.py`；源字体在 `/home/user/fontsrc`，没有的话下载方法见 jeyx 的 PROGRESS.md）。

## 计划

1. 史料检索 → `facts.md`（出处 + 置信度 + 能说 / 不能说）
2. 分镜旁白 → `script.json`（估计 2:30–3:00）
3. 动作系统扩展：疾跑跳（sprint-jump，原版的起跳加速）、跳一格 / 两格 / 三格的空隙、贴边起跳、落地、跳梯子 / 藤蔓、掉下去回到存档点
4. 整期 `scenes.js`：一张跑酷图（关卡一段段对应历史），按估计时间轴抽帧检查
5. 配音（多个云端会话并行）→ 真时间轴 → 字体裁剪、音效、混音 → 按真时间轴复查
6. 分段渲染（多个云端会话）→ 拼接 → **1080p 先提交仓库** → 720p60 预览发用户 → 关掉定时任务
7. 封面、字幕、`publish.md`、README

## 进度

- [x] 接入 `paoku`，复制 EP04 的工具链和代码，写 `CLAUDE.md`、本文件、`FEEDBACK.md`
- [x] 史料检索 → `facts.md`（12 条 + 能说 / 不能说；钩子：2011 年 9 月 Beta 1.8 加入疾跑，疾跑跳才能跨四格）
- [x] 分镜旁白 → `script.json`（9 段 24 句，估计 2:45：冷开场先跳 → 现实跑酷的来历 → 不能疾跑的年代（失败一次、回存档点）→ Beta 1.8 疾跑 → 跑酷图 → 服务器（Minr、Hypixel）→ 跳法的名字 → Parkour Paradise → Parkour Civilization → 最后一跳）
- [x] 动作系统扩展（`motion.js`）：空中控制改回原版、疾跑起跳前冲按原版结果校准（平地疾跑最远 4 格、3+1；走着跳最远 3 格；`tools/jumptest.mjs`）、卡边起跳 `edgeJump`、掉落 `fallY`、梯子 / 藤蔓（2.35 格/秒）
- [x] 跑酷图 + 怎么跑 → `src/course.js`（不依赖 THREE，`node tools/coursetest.mjs ep05-parkour` 按时间轴跑一遍模拟、列出每次起跳 / 掉落 / 晚开始的段）；整期 `scenes.js`（存档点、计时、掉落一次回存档点、信标终点、进度、卡片、封面）；按估计时间轴抽帧看过

## 下一步

配音（4 个云端会话在跑：session_012Uj5ydwXPaAjUgZa71jd3K P01–P06、session_012Uj5yeTfNHKs9sqvcUKvQX P07–P12、session_012Uj5ybqXvLuhuEn5G4unUa P13–P18、session_012Uj5yfjqVF39Ce3p2JdZc1 P19–P24）。四批都推上来以后：`git pull` → `python3 tools/tts.py ep05-parkour` 出真时间轴 → `node tools/coursetest.mjs ep05-parkour` 查有没有晚了 / 掉下去 → 抽帧复查 → 字体裁剪、`render.mjs cues`、`audio.py` 混音 → 分段渲染。（原计划：配音分给 4 个云端会话（P01–P06、P07–P12、P13–P18、P19–P24，各自 `tools/tts.py ep05-parkour --only ...` 后推送 `data/tts/`）；本机同时写动作系统扩展（疾跑跳、梯子）和整期 `scenes.js`。四批都推上来以后：`git pull` → `python3 tools/tts.py ep05-parkour` 出真时间轴。

## 环境（新会话要先装好）

```bash
pip install "sherpa-onnx>=1.12" numpy soundfile scipy fonttools brotli praat-parselmouth
pip install --index-url https://download.pytorch.org/whl/cpu torch torchaudio && pip install qwen-tts
python3 tools/hf_download.py Qwen/Qwen3-TTS-12Hz-1.7B-Base      # 需要环境放行 huggingface.co；断了重跑会续传
mkdir -p models && cd models    # 不进仓库（.gitignore）
R=https://github.com/k2-fsa/sherpa-onnx/releases/download
curl -LO $R/asr-models/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17.tar.bz2 && tar xjf sherpa-onnx-sense-voice-*.tar.bz2 && rm sherpa-onnx-sense-voice-*.tar.bz2
```

渲染需要 playwright 和 Chromium（云端容器里已经预装）。
