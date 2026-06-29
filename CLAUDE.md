# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project does

`jumpcutter.py` is a single-file Python 3 CLI tool that re-encodes a video file to play at one speed during loud sections and a different (usually much faster) speed during silent sections, effectively auto-cutting dead air from recordings. It also supports downloading directly from YouTube.

## Running the tool

**Prerequisites:** Python 3, `ffmpeg` on PATH, and Python dependencies:

```bash
pip install -r requirements.txt
```

**Basic usage:**

```bash
# From a local file
python jumpcutter.py --input_file video.mp4

# From YouTube
python jumpcutter.py --url https://www.youtube.com/watch?v=...

# Key options
python jumpcutter.py --input_file video.mp4 \
  --silent_threshold 0.03 \   # 0–1; frames quieter than this are "silent"
  --sounded_speed 1.00 \      # playback speed for loud sections
  --silent_speed 5.00 \       # playback speed for silent sections; use 999999 for hard cuts
  --frame_margin 1 \          # buffer frames kept around speech transitions
  --output_file out.mp4
```

**Nix:**

```bash
nix-build            # wrapped script with all dependencies + ffmpeg
nix-build -A bundle  # single portable binary
```

## Processing pipeline

The script is entirely procedural and runs top-level code on execution (there is no `if __name__ == '__main__'` guard, so it cannot be safely imported). The pipeline is:

1. **Extract frames** — `ffmpeg` dumps every frame as `TEMP/frame######.jpg`
2. **Extract audio** — `ffmpeg` writes `TEMP/audio.wav` at the configured sample rate
3. **Detect frame rate** — parsed from `ffmpeg`'s stderr output into `TEMP/params.txt`
4. **Classify frames** — each frame's audio chunk is compared against `SILENT_THRESHOLD * maxAudioVolume`; a `FRAME_SPREADAGE`-frame margin is applied around loud frames
5. **Build chunks** — consecutive same-type frames form a chunk (start, end, is_loud)
6. **Time-stretch audio** — `audiotsm.phasevocoder` re-samples each chunk's audio at the target speed; a 400-sample linear fade is applied at every transition boundary to prevent clicks
7. **Remap frames** — output frames are copied from input frames scaled by `NEW_SPEED[chunk_type]`
8. **Re-encode** — `ffmpeg` reassembles frames + new WAV into the output file
9. **Cleanup** — `TEMP/` is deleted

`NEW_SPEED` is a two-element list: `[silent_speed, sounded_speed]`, indexed by the chunk's `is_loud` flag (0 = silent, 1 = loud).

## Known issues / gotchas

- **Bug on line 102**: `ffmpeg -i TEMP/input.mp4` should be `ffmpeg -i INPUT_FILE`. This command is used only to populate `params.txt` for frame-rate detection; it currently fails silently, so the frame rate falls back to `--frame_rate` (default 30).
- **No test suite** — there are no automated tests.
- **TEMP/ collision** — if a previous run was interrupted, `TEMP/` will still exist and the script will abort with an assertion error. Delete it manually before retrying.
- **Division by zero** — `getMaxVolume` returns 0 for a video with completely silent audio, causing a divide-by-zero when normalising chunks.
- **`Pillow` (`PIL.Image`) is imported but never used.**
- **Shell injection** — `subprocess.call(..., shell=True)` is used throughout with filenames interpolated directly into the command string. File paths with spaces or shell metacharacters will break the command.
- **`default.nix` targets Python 2** but the README and code require Python 3; the nix build is likely broken.
