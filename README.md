# 🎬 VideoLingo Skill

<p align="center">
  <img src="assets/demo.gif" alt="VideoLingo Demo" />
</p>

> *AI 视频字幕处理 — 自动生成字幕、翻译、配音，一键完成。*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Standard-green)](https://agentskills.io)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-blue)](https://skills.sh)
[![Multi-Runtime](https://img.shields.io/badge/Runtime-Claude%20Code%20·%20Codex%20·%20Cursor%20·%20Hermes-blueviolet)](#installation)

<br>

**自动处理视频，生成专业字幕，支持多语言翻译和配音。**

<sub>基于开放的 [Agent Skills](https://agentskills.io) 协议，可在 Claude Code、Codex、Cursor、OpenClaw、Hermes Agent 等 50+ 兼容 runtime 中运行。</sub>

<br>

---

## ✨ 功能

- 🎥 **智能字幕生成** — 自动识别视频语音，生成精准字幕
- 🌐 **多语言翻译** — 支持 100+ 语言翻译
- 🎙️ **AI 配音** — 多种音色可选
- 📝 **字幕编辑** — 自动断句优化
- 🔊 **音视频分离** — 分离人声和背景音

---

## 🚀 快速开始

### 安装

```bash
# 克隆项目
git clone https://github.com/JUJING-DEEP/videolingo-skill.git
cd videolingo-skill

# 初始化依赖
cd /Users/apple/video-workflow/VideoLingo
source .venv11/bin/activate
pip install -r requirements.txt
```

### 使用

```
帮我处理这个视频，生成字幕
```

---

## 📖 使用流程

```
用户：帮我处理这个视频
     ↓
Skill 检测触发词
     ↓
🔴 确认执行（展示视频信息）
     ↓
启动 VideoLingo 服务
     ↓
上传视频 → 选择处理模式
     ↓
下载结果 → 保存到桌面
     ↓
🔴 询问是否发布到 GitHub
```

---

## 📁 项目结构

```
videolingo-skill/
├── SKILL.md                      # Skill 核心逻辑
├── README.md                     # 本文档
├── README_EN.md                 # English version
└── LICENSE                      # MIT License
```

---

## 🔗 相关链接

**主项目：** [Huanshere/VideoLingo](https://github.com/Huanshere/VideoLingo)

**安装命令：**
```bash
npx skills add JUJING-DEEP/videolingo-skill
```

---

## 👤 作者

**巨鲸r** · 全网同号

---

## 📄 License

MIT — 随便用，随便改，随便分发。

---

<div align="center">

MIT License © [JUJING-DEEP](https://github.com/JUJING-DEEP)

</div>
