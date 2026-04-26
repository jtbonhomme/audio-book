# audio-book

Two Go command-line tools for producing and analysing `.m4b` audiobook files compatible with Apple Books on macOS and iOS.

## Tools

| Tool | Location | Purpose |
|---|---|---|
| `audio-book` | `cmd/audio-book` | Convert MP3 + cover image + chapter list → `.m4b` |

## Prerequisites

| Tool | Install |
|---|---|
| Go 1.21+ | https://go.dev/dl/ |
| ffmpeg + ffprobe | `brew install ffmpeg` |
| AtomicParsley | `brew install atomicparsley` |

> **Note:** `ffprobe` ships with `ffmpeg` — installing one installs both.  
> AtomicParsley is required by `audio-book` to set the iTunes `stik=Audiobook` atom and embed cover art in the format that iOS Books expects.

## Build

```bash
go build -o audio-book ./cmd/audio-book
```

---

## audio-book

Converts a `.mp3` file into a `.m4b` audiobook with embedded chapters and cover art, ready for Apple Books on macOS and iOS.

### Usage

```bash
./audio-book \
  -audio    recording.mp3 \
  -cover    cover.jpg \
  -chapters chapters.json \
  [-output  mybook.m4b] \
  [-bitrate 128k]
```

| Flag | Default | Description |
|---|---|---|
| `-audio` | *(required)* | Source MP3 file |
| `-cover` | *(required)* | Cover image (`.png` or `.jpg`) |
| `-chapters` | *(required)* | JSON file describing chapters (see format below) |
| `-output` | `<audio-name>.m4b` | Output file path |
| `-bitrate` | `128k` | AAC encoding bitrate (`64k`, `128k`, `192k`, …) |

### Chapter JSON format

```json
{
  "title":  "My Audio Book",
  "author": "Author Name",
  "year":   "2024",
  "chapters": [
    { "title": "Introduction", "start": "00:00:00" },
    { "title": "Chapter 1",    "start": "00:03:15" },
    { "title": "Chapter 2",    "start": "00:45:00" },
    { "title": "Conclusion",   "start": "01:30:00.500" }
  ]
}
```

- `start` uses `HH:MM:SS` or `HH:MM:SS.mmm` format.
- Chapter `end` times are computed automatically: each chapter ends where the next begins; the last chapter ends at the total audio duration.
- Chapters are sorted chronologically before processing, so order in the JSON file does not matter.

### How it works

The conversion runs in two steps:

1. **ffmpeg** — re-encodes the MP3 as AAC, embeds chapter timing atoms.
2. **AtomicParsley** — embeds the cover art in the `covr` iTunes atom and sets `stik=Audiobook` (media kind 2), which is the marker iOS Books uses to identify the file as an audiobook rather than generic audio.


