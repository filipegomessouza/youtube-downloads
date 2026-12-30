# Youtube Video Downloader

A simple command-line tool written in Python to download videos and playlists from YouTube, either as MP4 video files or as MP3 audio files. The idea is to keep the process as straightforward as possible: you pass a link and a few flags, and the script takes care of fetching the content and saving it to a folder of your choice. Under the hood it uses [yt-dlp](https://github.com/yt-dlp/yt-dlp), one of the most actively maintained YouTube download libraries, so it keeps working even when YouTube changes its internals.

## Features

The tool covers the four most common download scenarios, combining two choices: whether the link points to a single video or to a whole playlist, and whether you want the full video or only the audio. Videos are saved in the best available quality, and audio is extracted and converted to MP3 at 192 kbps. When downloading playlists, unavailable or private videos are skipped instead of interrupting the whole process.

1. [Download Video as MP4](#vmp4)
2. [Download Video as MP3](#vmp3)
3. [Download Playlist as MP4](#pmp4)
4. [Download Playlist as MP3](#pmp3)

## Technologies

The project is written in pure Python and relies on a small set of dependencies. The main download engine is **yt-dlp**, which is used by the command-line script. The repository also includes an alternative implementation based on **pytube**, kept behind the same `Downloader` interface, which makes it easy to swap libraries if one of them stops working. MP3 conversion is done by **FFmpeg**, which yt-dlp calls automatically after downloading the audio stream.

*Programming Language:*

```
Python 3.10.6
```

*Libraries:*

```
pytube 15.0.0
yt-dlp 2026.3.17
```

*External tools:*

```
FFmpeg (required for MP3 downloads)
```

## Prerequisites

Before installing the project, make sure you have Python 3.10 or newer and `pip` available on your machine. If you plan to download audio as MP3, you also need FFmpeg installed and available in your `PATH`, since yt-dlp uses it to convert the downloaded audio. Video downloads (MP4) work without FFmpeg.

```bash
# Ubuntu / Debian
sudo apt install ffmpeg

# macOS (Homebrew)
brew install ffmpeg

# Windows (winget)
winget install Gyan.FFmpeg
```

## Installation

Start by cloning this repository to your machine. It is recommended to create a virtual environment so the project's dependencies don't conflict with other Python packages installed on your system. Then install the libraries listed in `requirements.txt`, which pins the versions the project was tested with.

```bash
git clone https://github.com/filipegomessouza/youtube-downloads.git
cd youtube-downloads

python3 -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

If you prefer, you can also install the libraries individually:

```bash
pip install pytube
pip install yt-dlp
```

## How to Use

Everything is done through the `main.py` script, configured with command-line flags. The only required flag is the link; all the others have default values, so the simplest call downloads a single video as MP4 into the `downloads` folder. To change that behavior, tell the script whether the link is a playlist, whether you want only the audio, and where the files should be saved.

```bash
python3 main.py -l {LINK} -p {IS_PLAYLIST} -a {ONLY_AUDIO} -d {DIRECTORY}
```

| Flag | Long form | Description | Accepted values | Default |
|------|-----------|-------------|-----------------|---------|
| `-l` | `--link` | Link of the video or playlist. **Required.** | Any YouTube URL | — |
| `-p` | `--playlist` | Whether the link is a playlist. | `y` or `n` | `n` |
| `-a` | `--audio` | Whether to download only the audio as MP3. | `y` or `n` | `n` |
| `-d` | `--dir` | Folder where the files will be saved, relative to the current directory. Created automatically if it doesn't exist. | Any path | `downloads` |

Files are named after the video title (for example, `downloads/My Video.mp4`).

## Examples

The examples below show one command for each of the four supported scenarios. They all save the files into the `downloads` folder, but you can replace it with any path you want. Remember to wrap the link in quotes, since YouTube URLs often contain characters like `&` that the shell would otherwise interpret.

<div id="vmp4"/>

### 1. Download Video as MP4

Downloads a single video in the best quality available.

```bash
python3 main.py -l "https://www.youtube.com/watch?v=ff8UwvPK0G4&ab_channel=vkgoeswild" -p n -a n -d downloads
```

<div id="vmp3"/>

### 2. Download Video as MP3

Downloads only the audio of a single video and converts it to MP3 (requires FFmpeg).

```bash
python3 main.py -l "https://www.youtube.com/watch?v=ff8UwvPK0G4&ab_channel=vkgoeswild" -p n -a y -d downloads
```

<div id="pmp4"/>

### 3. Download Playlist as MP4

Downloads every video in the playlist, one after another.

```bash
python3 main.py -l "https://www.youtube.com/playlist?list=PLS0vbAcrcuiXONnlAuD5n3urOwY1foq8n" -p y -a n -d downloads
```

<div id="pmp3"/>

### 4. Download Playlist as MP3

Downloads the audio of every video in the playlist as MP3 files (requires FFmpeg).

```bash
python3 main.py -l "https://www.youtube.com/playlist?list=PLS0vbAcrcuiXONnlAuD5n3urOwY1foq8n" -p y -a y -d downloads
```

## Info about Flags

If you forget which flags are available or what values they accept, the script has a built-in help message generated by `argparse`. Running it with `-h` (or `--help`) lists every flag with its description and default value, without downloading anything.

```bash
python3 main.py -h
```

## Project Structure

The code is organized so that the command-line interface is independent from the library that actually performs the downloads. `main.py` only parses the flags and calls the right method on a `Downloader`, an abstract class that defines the four operations (video, audio, video playlist, audio playlist). Each library has its own implementation of that interface, so adding a new download engine means creating a new class without touching the rest of the code.

```
youtube-downloads/
├── main.py                        # CLI entry point (argument parsing)
├── downloaders/
│   ├── core/downloader.py         # Abstract Downloader interface
│   ├── yt_dlp_downloader.py       # Implementation using yt-dlp (default)
│   └── pytube_downloader.py       # Alternative implementation using pytube
├── enums/                         # Enums for y/n options and file extensions
├── helpers/utils.py               # Path helpers
└── requirements.txt
```

## Video Explanation

If you'd rather see the tool in action before trying it yourself, there is a video on YouTube that walks through the installation and shows each of the download modes being used. It's a good starting point if you're not used to running Python scripts from the terminal.

<a href="https://www.youtube.com/watch?v=lzCn83Mq9os&ab_channel=FilipeGomes">Click here</a> to watch a demonstration of how to use this project.

## Disclaimer

This project was built for personal and educational purposes. Only download content that you own or have permission to download, and respect YouTube's Terms of Service and the copyright of content creators.
