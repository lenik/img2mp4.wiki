# Usage

## Basic Syntax

```bash
img2mp4 [OPTIONS] IMAGE...
```

## Options

### Output Options

- **`-o, --output FILE.EXT`**: Output file. Default uses the first IMAGE name with `.mp4` extension. Default codec is H.265 (use `-4` for H.264, or `.webm` extension for VP9).

### Video Encoding Options

- **`-g, --resize SIZE(W|WxH|W*H)[TYPE]`**: Resize images to fit within SIZE. Default 1080 means height 1080. Can specify `WxH` or `W*H` for width and height. Type can be `p` or `i`, for example `1080i`, `4kp`.
- **`-r, --fps FPS`**: Frame rate (default: 29.97)
- **`--crf CRF NUM`**: Specify constant rate factor (lower = higher quality, larger file)
- **`-b, --bandwidth NUM[unit=M]`**: Specify bandwidth (bps), e.g., `4M`
- **`-4, --h264`**: Use H.264 codec (default: H.265)
- **`-5, --h265`**: Use H.265 codec (default, can be omitted)

### Subtitle Options

- **`-t, --theme NAME`**: Specify subtitle theme (default: `split`)
  - `split`: Subtitle at top left and bottom right
  - `simple`: Subtitle at bottom right
  - `large`: Subtitle at bottom center
- **`-F, --filetime`**: Use file modification time instead of EXIF (default: use EXIF)
- **`-e, --exif FIELD`**: Use specific EXIF field, `DateTimeOriginal` by default
- **`-S, --nosubsec`**: Ignore subsecond fields (default: included)
- **`--timezone OFFSET`**: Timezone offset (default: auto-detected from system)

### Logging Options

- **`-q, --quiet`**: Quiet mode (decrease loglevel, can be specified multiple times)
- **`-v, --verbose`**: Verbose output (use `-vv`, `-vvv` for more detail)

### General Options

- **`-h, --help`**: Show help message and exit
- **`--version`**: Show version information and exit

## Subtitle Themes

### split (default)

Subtitle at top left and bottom right:
- **Top left**: Date (e.g., "2025-12-18")
- **Bottom right**: Time with timezone (e.g., "03:21:53.123 +0800")

Uses small monospace font (FiraCode preferred).

### simple

Subtitle at bottom right:
- **Format**: Full datetime (e.g., "2025-12-18 03:21:53.123 +0800")

Uses small monospace font (FiraCode preferred).

### large

Subtitle at bottom center:
- **Format**: Large formatted datetime (e.g., "Thu Dec 18 03:21:53.123 PM CST 2025")

Uses large sans-serif font.

## EXIF Fields

Case-insensitive field names:
- **`9003`** / **`Original`** / **`Taken`** / **`DateTimeOriginal`** (default)
- **`9004`** / **`Digitized`** / **`DateTimeDigitized`**
- **`0132`** / **`Modify`** / **`Modified`** / **`FileModifyDate`** / **`Date`**

## Encoding Reference

| Resolution | Recommended Bitrate | Recommended CRF | Recommended FPS |
|------------|---------------------|----------------|-----------------|
| 4K         | 20–35 Mbps          | 18–22          | 30/60           |
| 1080p      | 5–8 Mbps            | 20–23          | 30/60           |
| 720p       | 2.5–5 Mbps          | 23–25          | 30              |

## Logging Levels

The tool uses a custom logging system with different verbosity levels:

- **Default**: Shows basic progress and warnings
- **`-q`**: Quiet mode (suppress progress messages)
- **`-qq`**: Very quiet (only errors)
- **`-v`**: Verbose (shows ffmpeg command)
- **`-vv`**: More verbose (additional debug info)
- **`-vvv`**: Maximum verbosity (all debug messages)

