# DownloadURL2

Custom ComfyUI node pack for downloading videos from URLs with UI preview support.

## Features

- Downloads videos from any URL (fal.ai, etc.)
- Saves directly to ComfyUI output folder
- Shows downloaded video in ComfyUI UI/queue
- Automatic timestamped filenames

## Installation

1. Copy the `downloadurl2` folder to your `ComfyUI/custom_nodes/` directory
2. Restart ComfyUI

## Node

### Download Video from URL

Downloads a video from a URL and displays it in the ComfyUI interface.

**Inputs:**
- `video_url` (STRING): The video URL to download (e.g., from fal.ai API)
- `filename_prefix` (STRING): Prefix for the saved filename (default: "video")

**Output:**
- `saved_path` (STRING): Full filepath where the video was saved

**Category:** video

## Usage

Connect any node that outputs a video URL to this node:

```
[Fal-api Video Generation] → STRING → [Download Video from URL]
```

The video will:
1. Download from the URL
2. Save to `ComfyUI/output/{prefix}_{timestamp}.mp4`
3. Display in the ComfyUI UI

## Example

```
Kling Video Node → video_url (STRING) → Download Video from URL
```

The downloaded video appears in your queue and is saved to the output folder.
