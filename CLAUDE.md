# CLAUDE.md

## Project overview

Two Go CLI tools for producing and analysing `.m4b` audiobook files.

- `cmd/audio-book` — MP3 + cover + chapters JSON → `.m4b` (Apple Books compatible)

Module: `github.com/jtbonhomme/audio-book`  
Go version: 1.21+ (no external Go dependencies — stdlib only)

## Build

```bash
go build ./...                          # build both binaries in place
go build -o audio-book ./cmd/audio-book
```

## External runtime dependencies

All three must be on `$PATH` at runtime. The programs check and report missing tools before doing any work.

| Binary | Package | Purpose |
|---|---|---|
| `ffmpeg` | `brew install ffmpeg` | Audio encoding, chapter atom embedding |
| `ffprobe` | ships with ffmpeg | Audio duration probing |
| `AtomicParsley` | `brew install atomicparsley` | iTunes `stik` atom + `covr` cover art |

## Architecture notes

### audio-book two-step pipeline

iOS Books requires the `stik=2` (Audiobook) iTunes atom and cover art in the `covr` atom. ffmpeg cannot write these atoms directly, so the pipeline is split:

1. **ffmpeg** — MP3 → AAC, writes chapter atoms via a `ffmetadata` temp file (`/tmp/audiobook_ffmeta.txt`). No cover art video stream.
2. **AtomicParsley** — reads the intermediate `.m4b`, adds `stik`, `covr`, and text metadata, writes the final file.

Do **not** re-merge these steps or use ffmpeg's `-map 1:v -disposition:v:0 attached_pic` approach for cover art — that embeds cover as a video stream which macOS Books accepts but iOS Books rejects.

### Chapter ordering

Chapters are sorted by start time after JSON parsing (`sort.Slice` in `main()`). ffmpeg rejects a `ffmetadata` file where any chapter's `END` < `START`, which happens when the source JSON is not chronological.

## Key files

```
cmd/audio-book/main.go   — audiobook generator
chapters.example.json    — sample chapter definition file
go.mod                   — module definition (no external deps)
```
