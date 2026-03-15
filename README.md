# Voice-chat

This repository contains a voice chatbot service built with Modal, FastAPI, and a frontend app.

## Project Structure

- `src/app.py`: Main web application service that serves static frontend files.
- `src/moshi.py`: WebSocket-based inference service using Moshi audio model and streaming audio/text responses.
- `src/common.py`: Shared Modal app configuration.
- `src/frontend/app.jsx`: Frontend React/JSX app (static app served by FastAPI).
- `src/frontend/index.html`: Frontend entrypoint.

## Quick Start

1. Install dependencies for local development (if not using Modal):
   - Python 3.11
   - FastAPI
   - Any other dependencies from code.

2. Run app (development):
   - Set up your environment and run your FastAPI app or Modal deployment (as configured).

3. Deploy with Modal:
   - Use `modal run src/app.py` and follow your Modal settings.

## File Naming & Code Process (for consistent commits)

Use a consistent naming process for new files:

1. **Python modules**: lowercase with underscores, e.g. `voice_service.py`, `audio_utils.py`.
2. **Classes**: `PascalCase`, e.g. `MoshiModel`, `WebsocketServer`.
3. **Functions**: `snake_case`, e.g. `reset_state`, `download_model`.
4. **Frontend files**:
   - React components: `ComponentName.jsx` or `component-name.jsx` for simple files.
   - HTML/CSS: plain lower-case with dashes.
5. Keep one responsibility per file where possible.

## Commit Message Template

Use clear commit message format for initial commit:

- `chore: initial commit`
- `feat: add moshi websocket service and frontend static mount`

## Notes

- This repo is built around Modal with GPU-based Moshi inference (`gpu="A10G"`).
- Model downloads are cached in `moshi-model-cache` volume.
