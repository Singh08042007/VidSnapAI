# VidSnapAI

VidSnapAI is a lightweight Flask application that turns uploaded media and a text prompt into a short-form AI-generated reel. It combines image/video input, ElevenLabs AI voice generation, and FFmpeg video assembly into a simple local reel creation workflow.

## Overview

This project is designed for creating vertical short-form reels from uploaded visual assets and a user-provided script. The workflow is straightforward:

1. A user uploads media files from the web interface.
2. The app stores the files and description in a unique folder under `user_uploads/`.
3. The background processor in `generate_process.py` detects the new upload.
4. It converts the provided text into spoken audio using ElevenLabs.
5. FFmpeg combines the media clips and the generated audio into a final vertical MP4 reel.
6. The finished reel is saved in `static/reels/` and displayed in the gallery.

## Features

- Upload one or more media files for reel creation
- Add a text prompt or description for the reel narration
- Generate realistic AI voiceover using ElevenLabs
- Stitch clips and audio together into a vertical reel using FFmpeg
- Preview completed reels in the gallery page
- Run locally as a simple Flask-based demo application

## Project Structure

```text
VidSnapAI/
├── config.py                 # ElevenLabs API key configuration
├── generate_process.py       # Background reel processing loop
├── main.py                   # Flask web application entry point
├── text_to_audio.py          # ElevenLabs speech synthesis logic
├── done.txt                 # Tracks processed upload folders
├── static/
│   ├── css/
│   ├── reels/
│   └── songs/
├── templates/
│   ├── base.html
│   ├── create.html
│   ├── gallery.html
│   └── index.html
├── user_uploads/
│   └── <unique-folder>/
│       ├── desc.txt
│       ├── input.txt
│       ├── audio.mp3
│       └── uploaded-media-files
├── README.md
└── requirements.txt          # Optional dependency list if added later
```

## Prerequisites

Before running the application, ensure you have the following installed:

- Python 3.9+
- Flask
- ElevenLabs Python SDK
- FFmpeg
- An active ElevenLabs API key

Install the required Python packages:

```bash
pip install flask elevenlabs
```

FFmpeg must also be installed and available in your system PATH.

## Configuration

Open [config.py](config.py) and add your ElevenLabs API key:

```python
ELEVENLABS_API_KEY="PASTE_YOUR_API_KEY_HERE"
```

Example:

```python
ELEVENLABS_API_KEY="your_actual_elevenlabs_api_key"
```

## Running the Application

Use the following startup order:

### 1. Start the Flask app

```bash
python main.py
```

This starts the web UI for uploading and previewing reels.

### 2. Start the processing worker

Open a second terminal and run:

```bash
python generate_process.py
```

This background process watches the `user_uploads/` folder for new projects and generates the final reel.

### 3. Open the app in your browser

After the server starts, open the local URL shown in the terminal, typically:

```text
http://127.0.0.1:5000
```

Then navigate to the Create Reel page and use the app as normal.

## Usage

1. Open the application in your browser.
2. Visit the Create Reel page.
3. Upload one or more video/image files.
4. Enter the description or script for the reel.
5. Submit the form.
6. Wait for the generation worker to create the audio and final reel.
7. Open the Gallery page to view the completed result.

## How It Works

- `main.py` handles the Flask interface and uploads.
- `generate_process.py` continuously checks for new folders and processes them.
- `text_to_audio.py` generates the narration MP3 using ElevenLabs.
- FFmpeg merges the uploaded media with the generated audio into a vertical reel saved in `static/reels/`.

## Troubleshooting

### API key error
If voice generation fails, verify that the API key in [config.py](config.py) is valid and correctly pasted.

### FFmpeg not found
If the reel generation fails, ensure FFmpeg is installed and added to your system PATH.

### Reel not showing in gallery
Check that:
- `main.py` is running
- `generate_process.py` is running
- files were uploaded into `user_uploads/<folder>`
- the processing loop completed without errors

## License

This project is intended for local demo and personal use. Add your preferred license if you plan to distribute or publish it further.
