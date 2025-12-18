# Advanced Topics

## EXIF Metadata Preservation

img2mp4 automatically copies EXIF metadata from the first source image to the output video file using `exiftool`. This includes:

- Camera make and model
- Exposure settings (ISO, aperture, shutter speed)
- GPS coordinates (if present)
- Original date/time information
- And all other EXIF fields

The tool also adds its own generator information to the `Software` field:
- Format: `img2mp4 1.0.0` (or existing value + `img2mp4 1.0.0`)

## Temporary File Management

The tool creates a temporary directory with symbolic links to your source images, using sequential filenames (e.g., `image001.jpg`, `image002.jpg`). This approach:

- Ensures proper ordering
- Handles long file paths
- Works reliably with ffmpeg's `image2` demuxer
- Automatically cleans up after processing

## Timezone Detection

By default, img2mp4 automatically detects your system's timezone offset. This is done by:

1. Checking the `TZ` environment variable
2. Reading system timezone configuration
3. Falling back to UTC if detection fails

You can override this with the `--timezone` option.

## Codec Selection

### H.265 (HEVC) - Default

- **Best compression** (smaller files for same quality)
- **Modern standard** (widely supported)
- **Recommended** for most use cases

### H.264 (AVC)

- **Better compatibility** (works on older devices)
- **Larger files** than H.265
- Use `-4` flag to select

### VP9

- **Web-optimized** codec
- **Open standard**
- Use `.webm` extension to select

## Subtitle Format

Subtitles are generated as ASS (Advanced SubStation Alpha) format files with:

- Dynamic timecodes based on image timestamps
- Custom styling per theme
- Font preferences (FiraCode for monospace, system sans for large)

The subtitle file is temporary and embedded directly in the video stream.

## Performance Tips

### For Large Image Sets

1. **Use appropriate CRF**: Higher CRF (25-28) for faster encoding
2. **Lower resolution**: Use `-g 720p` for faster processing
3. **Lower frame rate**: Use `-r 15` or `-r 24` for fewer frames

### For High Quality

1. **Use CRF 18-20**: Best quality, larger files
2. **Higher resolution**: Use `-g 4kp` for maximum detail
3. **Higher frame rate**: Use `-r 60` for smooth motion

### For Compatibility

1. **Use H.264**: `-4` flag for maximum device compatibility
2. **Lower resolution**: `-g 720p` works on most devices
3. **Standard frame rate**: `-r 30` is widely supported

## Bash vs Python Versions

Both implementations provide identical functionality:

### Python Version (`img2mp4`)
- Uses PIL/Pillow for EXIF extraction
- More robust error handling
- Better cross-platform support

### Bash Version (`img2mp4.sh`)
- Uses exiftool for EXIF extraction
- Lighter weight (no Python dependencies)
- Requires shlib for argument parsing

Choose based on your system's available tools and preferences.

## Integration with Other Tools

### Combine with Image Processing

```bash
# Resize images first, then convert
for img in *.jpg; do
    convert "$img" -resize 1920x1080 "resized_$img"
done
img2mp4 resized_*.jpg
```

### Extract Frames from Video

```bash
# Extract frames
ffmpeg -i input.mp4 frame_%04d.jpg

# Process and re-encode
img2mp4 frame_*.jpg -o output.mp4
```

### Batch Processing with find

```bash
# Process all images in subdirectories
find . -name "*.jpg" -exec img2mp4 {} + -o combined.mp4
```

## Custom Themes

While the tool comes with three built-in themes, you can modify the subtitle generation code to create custom themes. The themes are defined in the `generate_subtitle_file` function (Python) or equivalent in the bash version.

## Troubleshooting Encoding Issues

If you encounter encoding problems:

1. **Check ffmpeg version**: Ensure you have a recent version
2. **Verify codec support**: Run `ffmpeg -codecs | grep h265`
3. **Try H.264**: Use `-4` flag as fallback
4. **Check disk space**: Ensure sufficient space for output
5. **Use verbose mode**: `-v` to see ffmpeg output

