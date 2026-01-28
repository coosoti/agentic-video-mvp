# Setup Guide

## Prerequisites Installation

### 1. Install Ollama

Ollama is required for running local LLM models.

#### macOS
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

#### Linux
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

#### Windows
Download from: https://ollama.com/download

#### Verify Installation
```bash
ollama --version
```

#### Pull a Model
```bash
# Option 1: Mistral 7B (recommended for speed)
ollama pull mistral:7b

# Option 2: Llama 2 13B (better quality, slower)
ollama pull llama2:13b
```

#### Start Ollama Server
```bash
ollama serve
```

Keep this running in a separate terminal.

---

### 2. Install FFmpeg

#### macOS
```bash
brew install ffmpeg
```

#### Ubuntu/Debian
```bash
sudo apt update
sudo apt install ffmpeg
```

#### Windows
Download from: https://ffmpeg.org/download.html

#### Verify Installation
```bash
ffmpeg -version
```

---

### 3. Install Python Dependencies

```bash
cd python-pipeline

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Verify Manim installation
manim --version
```

Expected output: `Manim Community v0.18.0`

---

### 4. Install Node.js Dependencies

```bash
cd frontend
npm install
```

---

## Environment Configuration

1. Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

2. Edit `.env` if needed (defaults should work):
```env
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=mistral:7b
MANIM_QUALITY=medium_quality
```

---

## Testing the Setup

### Test 1: Verify Ollama
```bash
curl http://localhost:11434/api/generate -d '{
  "model": "mistral:7b",
  "prompt": "Hello, world!",
  "stream": false
}'
```

Should return JSON response.

### Test 2: Verify Manim
```bash
cd python-pipeline
manim --version
```

### Test 3: Test Python Environment
```bash
cd python-pipeline
source venv/bin/activate
python -c "import manim; import requests; print('All imports successful!')"
```

---

## Running the Application

### Terminal 1: Start Ollama (if not already running)
```bash
ollama serve
```

### Terminal 2: Start Frontend
```bash
cd frontend
npm run dev
```

Open browser to: http://localhost:3000

---

## Troubleshooting

### Ollama Connection Error
- Ensure `ollama serve` is running
- Check if port 11434 is available: `lsof -i :11434`
- Verify model is pulled: `ollama list`

### Manim Installation Issues
```bash
# Try upgrading pip first
pip install --upgrade pip

# Then reinstall Manim
pip install manim==0.18.0
```

### FFmpeg Not Found
```bash
# Verify FFmpeg is in PATH
which ffmpeg

# If not found, reinstall
```

### Port 3000 Already in Use
```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9

# Or use different port
PORT=3001 npm run dev
```

---

## Next Steps

Once setup is complete, proceed to the [Usage Guide](./usage.md) to generate your first video!
