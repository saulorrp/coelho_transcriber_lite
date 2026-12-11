# Coelho Transcriber Lite

[![Release](https://img.shields.io/github/v/release/saulorrp/coelho_transcriber_lite)](https://github.com/saulorrp/coelho_transcriber_lite/releases/latest)
![Python](https://img.shields.io/badge/python-3.12-blue)
![PyQt6](https://img.shields.io/badge/GUI-PyQt6-41cd52)
![Platform](https://img.shields.io/badge/platform-Windows-0078d4)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

**Desktop and command-line tool for transcribing sociolinguistic interviews
with speaker diarization, built for Brazilian Portuguese research corpora.**

*Ferramenta desktop e de linha de comando para transcrever entrevistas
sociolinguísticas com identificação de falantes, feita para corpora de
pesquisa em português brasileiro.*

---

## Overview

Coelho Transcriber Lite turns long interview recordings into time-coded,
speaker-labelled transcripts ready for linguistic analysis. It was designed
around the conventions of sociolinguistic interview corpora such as
VARSUL / FLP (Florianópolis, Santa Catarina): one line per speaker turn, the
interviewee marked as `F.`, and uncertain passages flagged for manual review.

It wraps two commercial speech-to-text engines behind a single interface, so a
researcher can process a whole folder of recordings without writing code, and
the same pipeline is exposed as a CLI for scripts and AI agents.

## Features

- **Two cloud engines, one pipeline**: Deepgram Nova-3 and AssemblyAI
  Universal, both with speaker diarization and Brazilian Portuguese as default.
- **Corpus-ready output**: one line per turn, as
  `[MM:SS - MM:SS] F. text`, with the main speaker (`F.`) suggested
  automatically from talk time and confirmed in a dialog.
- **Confidence flagging**: turns whose mean word confidence falls below 0.70
  are marked `[?]` / `[??]` for the transcriber to check.
- **Academic mode** (optional): sends the raw transcript through an LLM
  formatting pass that applies corpus conventions (hesitations, unintelligible
  passages, uncertain words) and keeps the raw version alongside.
- **Post-hoc speaker reassignment**: change who is `F.` after the fact and
  rewrite the transcript, with no new upload.
- **Batch processing** of a folder of files in background threads; the UI
  never blocks, even on two-hour recordings.
- **Privacy defaults**: Deepgram requests opt out of model training
  (`mip_opt_out=true`), and AssemblyAI transcripts are deleted from the
  provider's servers as soon as the local file is saved.
- **Auto-update**: checks GitHub Releases on start and offers a one-click
  update.
- Dark and light themes, adjustable font size, and support for
  `.mp3 .wav .m4a .mp4 .mkv .ogg .aac .flac .opus .webm .wma .mov`.

## Architecture

```
main_gui.py                       PyQt6 main window, settings, file queue
components/
  transcription_worker.py         QThread worker: upload, diarization, formatting, export
  transcriber.py                  Deepgram client
  transcriber_assemblyai.py       AssemblyAI client and LLM academic formatting
  updater.py                      GitHub Releases update check
dialogs/                          Speaker selection and update dialogs
widgets/                          Speaker manager widget
coelho_cli.py, coelho-cli.cmd     Headless CLI over the same worker
CoelhoTranscriber.spec            PyInstaller build spec
docs/                             Usage guide, publishing guide, changelog
```

Design choices:

- All network and file work runs in `QThread` workers that talk to the GUI
  only through `pyqtSignal`, so the interface stays responsive.
- The GUI and the CLI share one pipeline (`TranscriptionWorker`), so both
  produce identical output and read the same settings.
- API keys never live in the code or the app folder: they are read from
  environment variables or from a per-user `config.json` outside the
  repository.

## Installation

### Windows release

1. Download the latest zip from
   [Releases](https://github.com/saulorrp/coelho_transcriber_lite/releases/latest)
   and extract it.
2. Run `Instalar_Coelho_Lite.bat` (installs to `C:\Program Files\Coelho Lite`
   and creates a desktop shortcut), or run
   `CoelhoTranscriber\CoelhoTranscriber.exe` directly.
3. Open the app and paste your API key(s) in **Settings**.

Uninstall with `Desinstalar_Coelho_Lite.bat`.

### From source

```bash
git clone https://github.com/saulorrp/coelho_transcriber_lite.git
cd coelho_transcriber_lite
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main_gui.py
```

### Build the executable

```bash
pip install pyinstaller
pyinstaller --noconfirm CoelhoTranscriber.spec
```

The build is written to `dist/CoelhoTranscriber/`.

## Configuration

You need your own key from [AssemblyAI](https://www.assemblyai.com/) and/or
[Deepgram](https://deepgram.com/). Keys are looked up in this order:

1. Environment variables `ASSEMBLYAI_API_KEY` / `DEEPGRAM_API_KEY`
   (or a local `.env`, see [`.env.example`](.env.example));
2. `Documents\Coelho95 Transcriber\config.json`, written by the app's
   settings tab.

Transcripts are saved to `Documents\Coelho95 Transcriber\`. See
[docs/USAGE.md](docs/USAGE.md) for a step-by-step guide.

## Command line

`coelho_cli.py` runs the GUI pipeline without a window, for batch jobs,
scripts and AI agents. Nothing is uploaded unless `--confirmo-nuvem`
("I confirm cloud upload") is passed.

```bash
python coelho_cli.py transcrever interview.mp3 --so-plano --json   # dry run: what would be uploaded
python coelho_cli.py transcrever interview.mp3 --confirmo-nuvem    # transcribe; transcript on stdout
python coelho_cli.py transcrever folder/ --confirmo-nuvem --json   # batch, JSON summary
python coelho_cli.py falantes interview --json                     # speakers of a finished transcript
python coelho_cli.py trocar-f interview --falante 1                # make speaker 1 the F. (no upload)
python coelho_cli.py config --json                                 # where keys come from (never the keys)
```

| Exit code | Meaning |
|---|---|
| 0 | Success |
| 1 | Invalid option |
| 2 | API key missing |
| 3 | Engine or network failure |
| 4 | Upload not confirmed (dry run) |
| 5 | Audio not found or unsupported |
| 6 | Output already exists (use `--sobrescrever`) |

## Privacy and security

- No API keys are included in the repository or in the release builds.
- `config.json` and `.env` are git-ignored.
- Audio is sent only to the engine you choose, and only when you start a
  transcription. Academic mode also sends the transcript text to AssemblyAI's
  LLM gateway.
- Remember that interview recordings are personal data: check your research
  ethics protocol before uploading them to any cloud service.

## Development notes

This project was developed with substantial help from AI coding assistants,
with design, testing and review done by the author against real interview
data. It is a research utility provided as-is, without warranty.

## Author

**Saulo** · [github.com/saulorrp](https://github.com/saulorrp)

## License

[MIT](LICENSE)
