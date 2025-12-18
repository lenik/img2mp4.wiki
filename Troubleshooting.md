# Troubleshooting

## Common Issues

### "ModuleNotFoundError: No module named 'PIL'"

**Problem**: Python version missing Pillow dependency.

**Solution**:
```bash
pip install -r requirements.txt
# or
pip install Pillow
```

### "ffmpeg: command not found"

**Problem**: ffmpeg is not installed.

**Solution**:
```bash
# Debian/Ubuntu
sudo apt-get install ffmpeg

# Fedora/RHEL
sudo dnf install ffmpeg

# macOS
brew install ffmpeg
```

### "exiftool: command not found" (Bash version)

**Problem**: Bash version requires exiftool.

**Solution**:
```bash
# Debian/Ubuntu
sudo apt-get install libimage-exiftool-perl

# Fedora/RHEL
sudo dnf install perl-Image-ExifTool

# macOS
brew install exiftool
```

### Video file is too small or unplayable

**Problem**: Encoding failed or incomplete.

**Solutions**:
1. Check ffmpeg output with verbose mode:
   ```bash
   img2mp4 -v *.jpg
   ```

2. Verify input images are valid:
   ```bash
   file *.jpg
   ```

3. Try H.264 codec instead:
   ```bash
   img2mp4 -4 *.jpg
   ```

4. Check disk space:
   ```bash
   df -h .
   ```

### "No EXIF data found"

**Problem**: Images don't have EXIF metadata.

**Solutions**:
1. Use file modification time:
   ```bash
   img2mp4 -F *.jpg
   ```

2. Check if images have EXIF:
   ```bash
   exiftool image.jpg | head
   ```

### Timezone issues

**Problem**: Timecodes show wrong timezone.

**Solutions**:
1. Specify timezone explicitly:
   ```bash
   img2mp4 --timezone +0800 *.jpg
   ```

2. Check system timezone:
   ```bash
   date +%z
   timedatectl  # Linux
   ```

### "Permission denied" errors

**Problem**: Script not executable or insufficient permissions.

**Solutions**:
1. Make script executable:
   ```bash
   chmod +x img2mp4
   ```

2. Check write permissions for output directory:
   ```bash
   ls -ld /path/to/output/dir
   ```

### Out of memory errors

**Problem**: Processing too many/large images.

**Solutions**:
1. Process in smaller batches
2. Use lower resolution:
   ```bash
   img2mp4 -g 720p *.jpg
   ```
3. Increase system swap space

### Slow encoding

**Problem**: Encoding takes too long.

**Solutions**:
1. Use lower CRF (faster encoding):
   ```bash
   img2mp4 --crf 28 *.jpg
   ```

2. Lower resolution:
   ```bash
   img2mp4 -g 720p *.jpg
   ```

3. Lower frame rate:
   ```bash
   img2mp4 -r 15 *.jpg
   ```

4. Use hardware acceleration (if available):
   - Check ffmpeg hardware acceleration support
   - May require codec-specific flags

### Subtitles not appearing

**Problem**: Subtitles missing in output video.

**Solutions**:
1. Check if subtitles are embedded (not external):
   - img2mp4 embeds subtitles directly in video
   - Some players may not support embedded subtitles

2. Try different theme:
   ```bash
   img2mp4 -t simple *.jpg
   ```

3. Verify with verbose mode:
   ```bash
   img2mp4 -v *.jpg
   ```

### EXIF metadata not copied

**Problem**: Video file missing EXIF metadata.

**Solutions**:
1. Ensure exiftool is installed:
   ```bash
   which exiftool
   ```

2. Check if source image has EXIF:
   ```bash
   exiftool first_image.jpg
   ```

3. Verify with verbose mode:
   ```bash
   img2mp4 -v *.jpg
   ```

### "Unknown option" errors (Bash version)

**Problem**: Bash version using old argument parsing.

**Solutions**:
1. Ensure shlib is available:
   ```bash
   source /path/to/shlib
   ```

2. Check bash version (requires 4.0+):
   ```bash
   bash --version
   ```

## Getting Help

If you encounter issues not covered here:

1. **Check verbose output**: Use `-vvv` for maximum detail
2. **Check ffmpeg directly**: Try running ffmpeg commands manually
3. **File an issue**: [GitHub Issues](https://github.com/lenik/img2mp4/issues)
4. **Check logs**: Review any error messages carefully

## Debug Mode

For maximum debugging information:

```bash
img2mp4 -vvv *.jpg
```

This shows:
- All internal operations
- ffmpeg command line
- File processing details
- EXIF extraction results
- Subtitle generation details

