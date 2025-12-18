# img2mp4

Convert image series to video with timecode as subtitle.

## Overview

**img2mp4** is a command-line tool that converts a series of images into a video file with timecode subtitles extracted from EXIF data or file modification times. The tool supports multiple subtitle themes, configurable encoding options, and automatic timezone detection.

## Quick Start

```bash
# Basic usage
img2mp4 image1.jpg image2.jpg image3.jpg

# Resize to 1080p, 30fps
img2mp4 -g 1080p -r 30 *.jpg

# Use H.264 codec with CRF 20 (H.265 is default)
img2mp4 -4 --crf 20 -o output.mp4 *.jpg
```

## Features

- **Automatic timecode extraction** from EXIF metadata or file modification times
- **Multiple subtitle themes** (split, simple, large)
- **Flexible image resizing** with support for common resolutions (1080p, 4K, etc.)
- **Multiple codec support** (H.264, H.265, VP9)
- **EXIF metadata preservation** - copies metadata from source images to output video
- **Automatic timezone detection** from system settings
- **Two implementations** - Python and Bash versions available

## Installation

See [Installation](Installation) page for detailed instructions.

## Documentation

- [Installation](Installation) - How to install img2mp4
- [Usage](Usage) - Command-line options and usage
- [Examples](Examples) - Common use cases and examples
- [Advanced](Advanced) - Advanced features and configuration
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## Requirements

- Python 3.6+ (for Python version)
- Pillow (PIL) >= 10.0.0 (for Python version)
- ffmpeg
- exiftool (optional, for better EXIF support)

## Versions

Two implementations are provided:

1. **img2mp4** (Python): Full-featured implementation with PIL for EXIF extraction
2. **img2mp4.sh** (Bash): Lightweight bash implementation using exiftool

Both versions provide the same functionality and command-line interface.

## License

GPL-3.0-or-later

## Links

- [GitHub Repository](https://github.com/lenik/img2mp4)
- [Releases](https://github.com/lenik/img2mp4/releases)

