## Project snapshot

This repository provides standalone Windows (and cross-platform) executables for OpenAI Whisper and Faster-Whisper variants (Faster-Whisper, Faster-Whisper-XXL, and Pro). The main goal: ship portable CLI executables (PyInstaller) tuned for movie/transcription workloads with many audio preprocessing, VAD, and diarization options.

Key files: `README.md`, `changelog.txt` (release/history), `Releases` (prebuilt binaries). Use these to quickly understand feature history and default behavior.

## Big-picture architecture & purpose for code edits

- This repo packages Python-based ASR/transcription tools into standalone executables. The codebase centers around CLI entrypoints which accept many flags (model selection, VAD, audio filters, diarization, output formats).
- Important behaviors are implemented as command-line flags with default presets suitable for movie transcription (see changelog for new flags like `--batched`, `--diarize`, `--ff_*`, `--vad_method`, `--sentence`, `--model_preload`).
- Models are expected to live in `_models\\<name>` relative to the executable (autodownload supported). Executables auto-select GPU (CUDA) when available.

When modifying code, treat the CLI argument parsing and defaults as the product’s public contract. Changing defaults or flag names requires updates to docs and tests.

## Developer workflows (build, tests, debug)

- Build: this project distributes prebuilt executables via GitHub Releases. The repository contains PyInstaller-based build tooling and uses Python (not a compiled language). To reproduce builds locally, follow the project's existing build scripts (look for PyInstaller spec files and build scripts in the repo). The workspace includes a VS Code task named "build" that runs `msbuild` — this is not the primary build for the Python executables and likely relates to helper tooling; inspect tasks in `.vscode/tasks.json` if present.
- Running the CLI: run the executable in Releases (or locally-built exe) with `--help` to see all flags. Examples are in `README.md`.
- Debugging tips: add verbose/logging flags if present; examine the progress/title bar code (used for CLI progress). For GPU/VRAM issues check `--model_preload` and VRAM-freeing logic referenced in changelog (e.g., unload model bug fixes).

## Project-specific conventions & patterns

- CLI-first design: almost all behavior is exposed via flags; prefer adding flags over changing implicit behavior.
- Model locations: default model path is `_models\\faster-whisper-<model>` next to exe. Code that references model paths follows this convention — update both the lookup logic and docs together.
- Audio preprocessing: many audio filter options are exposed with `--ff_*` flags (e.g., `--ff_mdx_kim2` renamed to `--ff_vocal_extract mdx_kim2`). When adding filter logic, mirror the existing `--ff_` naming pattern and the `--ff_dump` behavior for debug files.
- VAD and diarization: multiple VAD backends are supported (`silero_*`, `pyannote_*`, `auditok`, `webrtc`) and can be selected with `--vad_method`. Diarization integrates with `--diarize`, `--num_speakers`, `--diarize_dump` and may auto-enable `--sentence`. Changing diarization behavior touches tandem logic across VAD, transcription and output formatting code paths.

## Integration points & external dependencies

- Models & hosting: models are downloaded from Hugging Face (Systran, Purfview) and stored locally. Any changes to autodownload must keep the same path layout to preserve user data.
- Native acceleration: CTranslate2, onnxruntime_gpu, CUDA/cuDNN, pyannote and other ML libs are used. Upgrading these can change GPU requirements (see changelog notes on CUDA/cuDNN compatibility). Keep dependency versions and PyInstaller hooks in sync.

## Examples of common patterns (from repo)

- Model autodownload & path rule: look for code that constructs `_models\\<name>` and check for `model_preload` logic (changelog references `--model_preload` automatic behavior).
- Audio filters plumbing: search for `ff_` or `ffmpeg` usage to find the preprocessing pipeline. Use `--ff_dump` to preserve intermediate files for debugging.
- VAD/diarization flow: search for `--vad_method`, `--diarize` handling and `--return_embeddings` output paths when adding or debugging features.

## What AI agents should do first (stepwise)

1. Read `README.md` and `changelog.txt` to understand which exe variant is primary (XXL is current primary as of latest changelog entries).
2. Grep for `--` to find CLI flags and confirm argument parsing entrypoint(s). Treat those files as high priority for changes.
3. Inspect model-loading code and path logic (`_models/*`) before touching downloads or default locations.
4. When touching audio/VAD/diarize code, run local transcriptions on a small audio sample to verify behavior and VRAM usage.

## Quick references (files & searches)

- README.md — usage examples and where releases live
- changelog.txt — history of flags, breaking changes, dependency notes
- Search patterns to run quickly:
  - `--ff_` to find audio filter flags
  - `--vad` or `vad_method` to find VAD/diarization code
  - `_models\\` to find model path logic
  - `model_preload` to find preload/unload logic

## Do/don't guidance (concrete)

- Do preserve CLI flag names and backward compatibility when possible; if renaming flags, update README and changelog entries.
- Do not change model storage paths silently — users rely on `_models\\` layout and autodownload.
- Do prefer adding flags for new behavior instead of implicit changes to defaults.

---

If any section is unclear or you'd like me to include file-level pointers (e.g., exact filenames for the CLI entrypoint, PyInstaller spec, or model loader), tell me which files to inspect and I'll expand the instructions with precise code references and examples.