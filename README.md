# Seed TTS Skills

用火山引擎豆包 Seed TTS 3.0 将文稿合成为 MP3，支持指定音色、语种和方言、情感标签与字词级字幕。

技能入口：[SKILL.md](SKILL.md)。将仓库克隆为客户端技能目录中的 `seed-tts`，或通过统一技能池链接到该目录。

```bash
python3 scripts/seed_tts.py config --show
python3 scripts/seed_tts.py voices --query 团子
python3 scripts/seed_tts.py generate --text '你好，欢迎收听。' --language zh --output outputs/intro.mp3
```

凭据由用户环境提供；仓库不包含 API Key。支持复用既有语音技能的本机配置，详见技能文档。
