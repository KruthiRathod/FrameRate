# FrameRate v0.1.0

Functional command-line video cadence audit. No editing, transcoding to a destination video, or source mutation.

## Quick start

Python 3.10+ and FFmpeg/ffprobe (tested with FFmpeg 7.1; requires `-fps_mode` support) must be on PATH. From the extracted source directory:

```sh
python -m framerate input.mov --output cadence.json
python -m framerate input.mov --duplicates --output repeats.csv
python -m framerate input.mov --stream 1 --output second-video.json
```

You may also `pip install .` locally if setuptools is already installed. The report path must be new and its parent must exist. JSON includes summary and per-frame records; CSV includes per-frame records and flags. Console prints the summary. Stream indices are relative to video streams (`v:0`, `v:1`), not global stream IDs. Exit 0 = audit ran successfully (not necessarily clean); 2 = usage, decoder or output error. Original/source files are never edited or deleted.

## Interpretation
- Decoded presentation timestamps from ffprobe's best-effort timestamp, expressed as exact integer stream ticks and approximate decimal seconds.
- Near-constant cadence allows one tick variation for timestamp rounding. Variable intervals, repeated/backward timestamps and missing timestamps are flagged as observations. A long interval candidate is more than twice the median positive interval and more than one tick above it. This heuristic is not a dropped-frame test or a declaration of source recording rate.
- Optional `--duplicates` decodes FFmpeg rawvideo in passthrough mode and computes SHA-256; consecutive identical output frame bytes (and byte size) count as exact repeats. Distinct raw pixels may represent visually similar frames, and identical output can be intentional. The report compares adjacent frames only. It is not perceptual similarity, a grading QC tool, a packet-level hash, or proof of missing original frames.
- Hashing requires fixed known decoded frame resolution/pixel format and matched probe/hash frame counts. Frame hashes depend on decoder and decoded format. Decode failures or mismatches fail closed. Header frame rates are metadata, not proof of actual capture rate. Last frame duration is not extrapolated.
- A before/after stat fingerprint rejects ordinary concurrent file changes but is not a source lock or cryptographic source integrity proof. Keep sources stable while auditing.
- Full frame probes and optional hashes require decoding the complete video and holding reports in RAM. Large movies can take time/storage. A failed write may leave a partial new report; existing paths are never overwritten. Windows/Linux CI is provided, not a claim of tested physical cameras, Windows GUI, macOS or all codecs.

## Tests
```sh
python -m unittest discover -s tests -v
```
Tests include synthetic constant, variable, and repeated-frame files plus injected timestamp anomalies and CLI safety. No commercial license selected or public distribution from this checkpoint.
