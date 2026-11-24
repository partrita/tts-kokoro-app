---
name: tts-kokoro-app
description: Local Text-to-Speech (TTS) and PDF-to-Audio skill powered by Kokoro-82M and VoxCPM. Convert text files or PDFs into MP3 speech via CLI, Python API, or a local Flask web app.
---

# tts-kokoro-app

Convert text or PDF documents into natural-sounding MP3 audio locally using **Kokoro-82M** or **VoxCPM**.

## Prerequisites

- **Python**: `>= 3.11.5`
- **uv**: Python package manager (`uv sync` creates the virtual environment and installs dependencies)
- **ffmpeg**: Required by `pydub` for MP3 export (`brew install ffmpeg` on macOS, `sudo apt-get install ffmpeg` on Debian/Ubuntu)

## Setup

```bash
uv sync
```

> Note: `kokoro`, `docling`, and PyTorch dependencies require several GB of disk space.

## Workflows

### 1. Convert Text File to MP3 (CLI)

Run `app/run.py` to synthesize speech from a `.txt` file:

```bash
uv run python -m app.run -i path/to/input.txt -n output_name -v af_heart -m kokoro
```

Options:
- `--input`, `-i`: Path to input UTF-8 text file (required).
- `--filename`, `-n`: Output filename without extension (default: `tts_audio`).
- `--voice`, `-v`: Kokoro voice ID, e.g. `af_heart` (US English, prefix `a`) or `bf_*` (British English, prefix `b`).
- `--model`, `-m`: `kokoro` (default) or `voxcpm` (`openbmb/VoxCPM1.5`).

The generated MP3 is saved to `static/audio/<filename>.mp3` at 64 kbps.

### 2. Convert PDF to Text, Then to Audio

Use `app/convert2txt.py` (powered by `docling`) to extract and clean text from a PDF before running TTS:

```bash
uv run python app/convert2txt.py -i path/to/document.pdf -o data -n extracted_text
uv run python -m app.run -i data/extracted_text.txt -n document_audio -m kokoro
```

### 3. Run the Local Web App & HTTP API

Start the Flask server on `http://127.0.0.1:5001/`:

```bash
uv run python -m app.main
```

You can also trigger synthesis via `POST /generate-audio`:

```json
{
  "text": "Hello from Kokoro TTS.",
  "voice": "af_heart",
  "speed": 1.0,
  "model_type": "kokoro"
}
```

Response:

```json
{
  "audio_path": "static/audio/tts_output.mp3"
}
```
