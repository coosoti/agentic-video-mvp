# 🎬 Agentic AI Video MVP

**Fully local, automated pipeline that converts a short script into a TikTok-ready, humorous stick-figure animation.**

## 🎯 Purpose

Create professional-quality vertical videos (9:16 aspect ratio) from simple text scripts using:
- Local LLM agents (Ollama/Mistral)
- Manim animation engine
- Zero API costs
- 100% offline capability

## ✨ Features

- **Script-to-Video Automation**: Paste script → Click button → Get MP4
- **Agentic AI Pipeline**: 4 specialized LLM agents process your script
- **Stick-Figure Animations**: Clean, humorous, shareable content
- **TikTok-Ready Output**: 1080x1920 MP4, 30fps
- **Fully Local**: No external API calls, completely free
- **No CLI Required**: Simple web interface

## 🏗️ Architecture

```
User Script
    ↓
Next.js Frontend (UI)
    ↓
Node.js Backend (API)
    ↓
Python Pipeline:
    ├─ Agent 1: Script Parser
    ├─ Agent 2: Scene Designer
    ├─ Agent 3: Image Prompt Generator
    ├─ Agent 4: Animation Planner
    └─ Manim Animator
    ↓
MP4 Video Output
```

## 📁 Project Structure

```
agentic-video-mvp/
├── python-pipeline/          # Core AI pipeline
│   ├── agents/               # LLM agents (4 agents)
│   ├── manim/                # Manim code generator & templates
│   ├── utils/                # Helper functions
│   ├── config/               # Configuration files
│   └── pipeline.py           # Main orchestrator
├── frontend/                 # Next.js application
├── backend/                  # Node.js API routes
├── pipeline_workspace/       # Working directory for jobs
└── docs/                     # Documentation
```

## 🚀 Quick Start

### Prerequisites

- **Python 3.11+**
- **Node.js 18+**
- **Ollama** (local LLM)
- **Manim Community** (animation engine)
- **FFmpeg** (video encoding)

### Installation

#### 1. Install Ollama

```bash
# macOS/Linux
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model (choose one)
ollama pull mistral:7b
# or
ollama pull llama2:13b
```

#### 2. Install FFmpeg

```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt install ffmpeg

# Verify installation
ffmpeg -version
```

#### 3. Install Python Dependencies

```bash
cd python-pipeline
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Verify Manim installation
manim --version
```

#### 4. Install Node.js Dependencies

```bash
cd frontend
npm install
```

### Usage

#### 1. Start Ollama (in separate terminal)

```bash
ollama serve
```

#### 2. Run the Application

```bash
# Terminal 1: Start Next.js frontend
cd frontend
npm run dev

# Open http://localhost:3000
```

#### 3. Generate Your First Video

1. Paste your script in the textarea
2. Click "Generate Video"
3. Wait for processing (~2-5 minutes)
4. Download your MP4!

## 📝 Example Script

```
SCENE 1:
Bob: "We need a new name. Something fresh."
Alice: "How about... Synergy Solutions?"
Bob: "That's terrible."

SCENE 2:
Bob: "What about... Cloud Nexus?"
Alice: "Even worse."

SCENE 3:
[Money starts falling from ceiling]
Bob: "Wait... I've got it. MONEY TREE VENTURES!"
Alice: "Perfect!"
[Both celebrate as money rains down]
```

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Next.js 14 + TypeScript + Tailwind CSS |
| **Backend** | Node.js API Routes |
| **LLM** | Ollama (Mistral 7B / Llama 2 13B) |
| **Animation** | Manim Community Edition |
| **Video Processing** | FFmpeg |
| **Storage** | Local Filesystem |

## 🔧 Development

### Project Status

This is an **MVP (Minimum Viable Product)**. Current features:
- ✅ Fully local operation
- ✅ Automated script parsing
- ✅ Stick-figure animations
- ✅ TikTok-ready output (9:16)
- ✅ Simple web interface

### Planned Enhancements (Phase 2)
- [ ] On-screen captions/dialogue bubbles
- [ ] Background music support
- [ ] Multiple style presets
- [ ] Live preview during rendering
- [ ] Batch video generation
- [ ] Advanced scene controls

### Contributing

This is currently a personal MVP project. Contributions welcome after initial release.

## 📄 License

MIT License - See LICENSE file for details

## 🙏 Acknowledgments

- **Manim Community** - Amazing animation engine
- **Ollama** - Making local LLMs accessible
- **Next.js** - Fantastic web framework

## 📧 Contact

For questions or issues, please open a GitHub issue.

---

**Built with ❤️ for content creators and AI enthusiasts**
