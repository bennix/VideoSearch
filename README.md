# Video Search Application

This application allows you to search through video content using transcribed audio. It supports both English and Chinese languages.

## Features

- Video transcription using OpenAI's Whisper
- Word extraction and indexing
- Search functionality with timestamp matching
- Video playback at specific timestamps
- Support for both English and Chinese text

## Installation

1. Install the required dependencies:
```bash
pip install -r requirements.txt
```

2. Install VLC media player (required for video playback)

## Usage

1. Run the application:
```bash
python main.py
```

2. Click "Open Folder" to select a directory containing video files
3. Click "Build Index" to process videos and create the search index
4. Use the search box to find specific content in the videos
5. Click on search results to play the corresponding video segments

## Notes

- Supported video formats: MP4, AVI, MOV
- The application creates an index file (`video_index.json`) in the video directory
- Use "Rebuild Index" to reprocess all videos in the directory

## Notice for users in the European Union (EU)

The maintainer offers this community release free of charge for education, research and personal experimentation. This describes the maintainer’s non-commercial distribution. Your rights to use, modify and redistribute the software are governed by the applicable licenses.

Back up important files before running experimental workflows. Use copies of your data and review any permissions you grant. Where a feature runs commands, automates a browser or modifies a system, test it in an isolated environment first. Verify AI-generated output before acting on it. If you enable an external service, review which files, prompts or other data it receives.

The software and any pre-built binaries are provided “as is” to the extent permitted by applicable law. Your mandatory rights under EU law remain unaffected.
