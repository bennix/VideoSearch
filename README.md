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

[MITNC-1.0](LICENSE) · [Independent work by bennix only / 仅限 bennix 可独立授权的原创内容](LICENSING.md)

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
