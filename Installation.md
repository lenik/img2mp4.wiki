# Installation

## From Source

### Python Version

1. Clone the repository:
```bash
git clone https://github.com/lenik/img2mp4.git
cd img2mp4
```

2. Install Python dependencies:
```bash
pip install -r requirements.txt
```

3. Make the script executable:
```bash
chmod +x img2mp4
```

4. Ensure `ffmpeg` is installed on your system:
```bash
# Debian/Ubuntu
sudo apt-get install ffmpeg

# Fedora/RHEL
sudo dnf install ffmpeg

# macOS
brew install ffmpeg
```

5. (Optional) Install `exiftool` for better EXIF support:
```bash
# Debian/Ubuntu
sudo apt-get install libimage-exiftool-perl

# Fedora/RHEL
sudo dnf install perl-Image-ExifTool

# macOS
brew install exiftool
```

### Bash Version

The bash version (`img2mp4.sh`) requires:
- `bash` 4.0+
- `ffmpeg`
- `exiftool` (required for bash version)
- `shlib` (for argument parsing and logging)

To use the bash version, simply make it executable:
```bash
chmod +x img2mp4.sh
```

## Debian Package

### Building from Source

1. Install build dependencies:
```bash
sudo apt-get install build-essential debhelper
```

2. Build the package:
```bash
dpkg-buildpackage -us -uc
```

3. Install the package:
```bash
sudo dpkg -i ../img2mp4_*.deb
```

### Installing Pre-built Package

Download the latest `.deb` package from the [Releases](https://github.com/lenik/img2mp4/releases) page and install:

```bash
sudo dpkg -i img2mp4_*.deb
```

If there are missing dependencies, install them with:
```bash
sudo apt-get install -f
```

## Development Installation

For development, you can use the Makefile to create symlinks:

```bash
make install-debug
```

This creates symlinks in `/usr/bin` and `/usr/share/bash-completion/completions` pointing to your development directory.

To remove:
```bash
make uninstall-debug
```

## Verification

After installation, verify that img2mp4 is working:

```bash
img2mp4 --version
```

You should see the version number printed.

