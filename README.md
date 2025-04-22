# FFmpeg Utils

A collection of powerful and user-friendly bash scripts for common FFmpeg operations. These tools simplify video processing tasks with enhanced error handling, validation, and intuitive interfaces.

## Tools

### ffconcat - Video Concatenation
Concatenate multiple video files into a single output file.

**Features:**
- Support for multiple video formats (mp4, avi, mov, mkv, wmv, flv, webm)
- Safe handling of filenames with spaces
- Format filtering
- Verbose mode and temporary file preservation
- Overwrite protection

**Usage:**
```bash
./ffconcat [OPTIONS] [OUTPUT_FILE]
```

**Examples:**
```bash
# Concatenate all video files in current directory
./ffconcat

# Create specific output file
./ffconcat my_movie.mp4

# Only concatenate MP4 files
./ffconcat -f mp4 result.mp4

# Verbose mode with temp file preservation
./ffconcat -v --keep-temp final.mp4
```

### ffcut - Video Segment Cutting
Extract video segments with precise timing control.

**Features:**
- Flexible time formats (HH:MM:SS, HH:MM:SS.mmm, seconds)
- Auto-generated output filenames with timestamps
- Stream copy (fast) or re-encoding (precise) options
- File size comparison
- Custom output filename support

**Usage:**
```bash
./ffcut [OPTIONS] START DURATION INPUT_FILE [OUTPUT_FILE]
```

**Examples:**
```bash
# Cut from 1:30 for 2 minutes
./ffcut 00:01:30 00:02:00 input.mp4

# Same using seconds
./ffcut 90 120 input.mp4

# Re-encode for precision
./ffcut -r 00:01:30 00:02:00 input.mp4

# Custom output filename
./ffcut -o segment.mp4 01:30:45 00:05:00 movie.mp4
```

### ffduration - Duration Detection
Get video duration in various formats with additional media information.

**Features:**
- Multiple output formats (human-readable, seconds, milliseconds)
- Additional media information display
- File integrity checking
- Stream information extraction
- File size reporting

**Usage:**
```bash
./ffduration [OPTIONS] INPUT_FILE
```

**Examples:**
```bash
# Get duration in HH:MM:SS format
./ffduration video.mp4

# Get duration in seconds
./ffduration -s video.mp4

# Get duration in milliseconds
./ffduration -m video.mp4

# Show all media information
./ffduration -a video.mp4
```

## Installation

### Prerequisites
- **FFmpeg** - Install from [ffmpeg.org](https://ffmpeg.org/download.html)
- **bc** (calculator) - Usually pre-installed on most systems
  - Ubuntu/Debian: `sudo apt-get install bc`
  - macOS: `brew install bc`
  - CentOS/RHEL: `sudo yum install bc`

### Quick Install
```bash
# Clone the repository
git clone https://github.com/yourusername/ffutils.git
cd ffutils

# Make scripts executable
chmod +x ffconcat ffcut ffduration

# Optional: Add to PATH
export PATH="$PATH:$(pwd)"
```

### System-wide Installation
```bash
# Copy to /usr/local/bin (requires sudo)
sudo cp ffconcat ffcut ffduration /usr/local/bin/
```

## Detailed Usage

### Common Options
All scripts support these common options:
- `-h, --help` - Show help message
- `-v, --verbose` - Enable verbose output

### Time Format Support
Scripts accepting time inputs support these formats:
- **HH:MM:SS** - Hours:Minutes:Seconds (e.g., `01:30:45`)
- **HH:MM:SS.mmm** - With milliseconds (e.g., `01:30:45.500`)
- **Seconds** - Decimal seconds (e.g., `90.5`)

### Supported Video Formats
- MP4, AVI, MOV, MKV, WMV, FLV, WEBM
- Both uppercase and lowercase extensions

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
