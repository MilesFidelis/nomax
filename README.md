# NOMAX v0.1

## Purpose
A modular voice-activated AI assistant. Built for field use, tested on a Linux Mint laptop.

## Dev Machine
- HP ZBook (2016/17)
- Linux Mint
- Python 3.12.3

## Project Structure
- `main.py` — Launches NOMAX and connects modules
- `voice.py` — Microphone and audio capture
- `wake.py` — Wake word detection
- `brain.py` — LLM connection (local or API)
- `logger.py` — Output and conversation logging
- `docs/` — Planning notes
- `logs/` — Daily session logs

## Setup
```bash
cd ~/Documents/_Development/nomax
source venv/bin/activate
pip install -r requirements.txt

