---
name: videolingo-skill
description: |
  视频字幕处理技能：自动生成字幕、翻译、配音。当用户说"处理视频"、"生成字幕"、"翻译字幕"、"给视频加字幕"、"视频字幕"、"处理这个视频"时自动触发。
  支持语音或文字输入，支持多种语言翻译，自动保存到本地桌面。
---

# VideoLingo Skill

## 职责

自动处理视频，生成专业字幕，支持翻译和配音。

## 触发条件

用户说以下任意内容时触发：
- 「处理视频」「生成字幕」「翻译字幕」
- 「给视频加字幕」「视频字幕」「字幕处理」
- 「帮我翻译这个视频的字幕」
- 语音输入包含上述关键词

## 执行流程

### 🔴 CHECKPOINT · 确认执行

**询问用户确认：**
```
我需要处理这个视频：
📹 文件：{文件名}
⏱️ 时长：{视频时长}

将执行以下操作：
1. 提取音频并识别字幕
2. 生成字幕文件
3. （可选）翻译成目标语言
4. （可选）生成配音

是否继续？(yes/no)
```

### Phase 1：信息收集

1. **确认视频文件路径**
   - 用户直接提供 → 使用提供的路径
   - 用户未提供 → 打开文件选择对话框让用户选择
2. **确认处理需求**
   - 只生成字幕
   - 生成字幕 + 翻译
   - 生成字幕 + 翻译 + 配音

### Phase 2：启动 VideoLingo

```bash
cd /Users/apple/video-workflow/VideoLingo
source .venv11/bin/activate
streamlit run st.py --server.headless true --server.port 8501
```

等待服务启动，访问 http://localhost:8501

### Phase 3：处理视频

1. **上传视频文件**到 VideoLingo 界面
2. **选择处理模式**：
   - 仅字幕生成
   - 字幕 + 翻译
   - 字幕 + 翻译 + 配音
3. **选择目标语言**（如需翻译）

### Phase 4：获取结果

1. **下载字幕文件**（SRT/VTT 格式）
2. **下载配音文件**（如需）
3. **下载处理后的视频**（如需烧录字幕）

### Phase 5：保存到桌面

```bash
# 创建输出目录
OUTPUT_DIR="/Users/apple/Desktop/VideoLingo-输出/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$OUTPUT_DIR"

# 复制结果文件
cp {字幕文件,配音文件,视频文件} "$OUTPUT_DIR/"

# 告知用户
echo "✅ 文件已保存到：$OUTPUT_DIR"
```

### Phase 6：发布到 GitHub（如需）

**🔴 CHECKPOINT · 询问用户**
```
是否要将这个视频项目发布到 GitHub？(yes/no)
```

- **用户说 yes** → 调用 github-publisher Skill 生成 README 并发布
- **用户说 no** → 完成任务

---

## 失败模式与 Fallback

| 触发条件 | 一线修复 | 仍失败则 |
|---------|---------|---------|
| VideoLingo 服务未启动 | 重新执行 Phase 2 启动命令 | 告知用户手动启动 |
| 视频格式不支持 | 提示用户转换格式 | 提供 FFmpeg 转换命令 |
| API 调用失败 | 检查 API Key 配置 | 使用本地模式（需配置 Ollama） |

---

## 注意事项

- ⚠️ 处理大视频可能需要较长时间，请耐心等待
- ⚠️ 翻译质量依赖 API 服务商
- ⚠️ 配音需要额外的 TTS 配置
- 📁 默认保存位置：桌面 VideoLingo-输出 文件夹
