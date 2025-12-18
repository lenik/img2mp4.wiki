# Examples

## Basic Usage

Convert a series of images to video:
```bash
img2mp4 image1.jpg image2.jpg image3.jpg
```

This creates `image1.mp4` with default settings (H.265, 29.97 fps, 1080p height).

## Resize and Frame Rate

Resize to 1080p and set frame rate to 30 fps:
```bash
img2mp4 -g 1080p -r 30 *.jpg
```

## Codec Selection

### H.264 (explicit)
```bash
img2mp4 -4 --crf 20 -o output.mp4 *.jpg
```

### H.265 (default, explicit)
```bash
img2mp4 -5 --crf 20 -o output.mp4 *.jpg
```

### VP9 (via .webm extension)
```bash
img2mp4 -o output.webm *.jpg
```

## Quality Control

### Using CRF (Constant Rate Factor)
Lower CRF = higher quality, larger file:
```bash
# High quality (larger file)
img2mp4 --crf 18 -o high_quality.mp4 *.jpg

# Balanced (default)
img2mp4 --crf 23 -o balanced.mp4 *.jpg

# Smaller file
img2mp4 --crf 28 -o smaller.mp4 *.jpg
```

### Using Bitrate
```bash
# 4K output with specific bandwidth
img2mp4 -g 4kp -b 25M *.jpg

# 1080p with 8 Mbps
img2mp4 -g 1080p -b 8M *.jpg
```

## Subtitle Themes

### Simple Theme
```bash
img2mp4 -t simple *.jpg
```

### Large Theme
```bash
img2mp4 -t large *.jpg
```

### Split Theme (default)
```bash
img2mp4 -t split *.jpg
```

## Time Source

### Use File Modification Time
```bash
img2mp4 -F *.jpg
```

### Use Specific EXIF Field
```bash
# Use DateTimeDigitized
img2mp4 -e DateTimeDigitized *.jpg

# Use FileModifyDate
img2mp4 -e FileModifyDate *.jpg
```

### Ignore Subseconds
```bash
img2mp4 -S *.jpg
```

### Specify Timezone
```bash
# UTC
img2mp4 --timezone +0000 *.jpg

# Pacific Time (UTC-8)
img2mp4 --timezone -0800 *.jpg
```

## Custom Resize

### Width x Height
```bash
# 1920x1080
img2mp4 -g 1920x1080 *.jpg

# 3840x2160 (4K)
img2mp4 -g 3840x2160 *.jpg
```

### Width * Height (alternative syntax)
```bash
img2mp4 -g 1920*1080 *.jpg
```

### Specific Height Only
```bash
# 1080 height (16:9 aspect ratio maintained)
img2mp4 -g 1080 *.jpg
```

## Verbosity

### Quiet Mode
```bash
# Suppress progress messages
img2mp4 -q *.jpg

# Very quiet (only errors)
img2mp4 -qq *.jpg
```

### Verbose Mode
```bash
# Show ffmpeg command
img2mp4 -v *.jpg

# More verbose
img2mp4 -vv *.jpg

# Maximum verbosity
img2mp4 -vvv *.jpg
```

## Complex Examples

### High-Quality 4K Video
```bash
img2mp4 -g 4kp -r 60 --crf 18 -b 30M -o 4k_output.mp4 *.jpg
```

### Archive with File Times
```bash
img2mp4 -F -t simple -g 1080p -r 30 -o archive.mp4 *.jpg
```

### Quick Preview (Lower Quality)
```bash
img2mp4 -g 720p -r 15 --crf 28 -o preview.mp4 *.jpg
```

### Batch Processing
```bash
for dir in */; do
    img2mp4 -o "${dir%/}.mp4" "$dir"/*.jpg
done
```

