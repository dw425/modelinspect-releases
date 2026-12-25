# ModelInspect

Load a language model on your own machine, run prompts through it, and read what it did: each answer
token by token with its close forks, a behaviour report, a trace, a neural signature, and a
qualification record you can export.

**v0.1.3, Public Preview.** Made by [Stanchion AI](https://stanchionai.com). The research behind it is at
[research.stanchionai.com](https://research.stanchionai.com).

This repository holds the releases only: the installable packages and their checksums. The source is
not published.

## The easiest way: VS Code

Install the **ModelInspect** extension from the
[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=StanchionAI.modelinspect).
From version 0.1.2 it downloads and sets up ModelInspect by itself the first time you start it:
nothing else to install. The extension currently sets up ModelInspect 0.1.0, which stays available
below.

## Install it yourself

You need [uv](https://docs.astral.sh/uv/getting-started/installation/). It fetches Python 3.12 for
you if you don't have it.

```bash
uv tool install --python 3.12 \
  --find-links https://github.com/dw425/modelinspect-releases/releases/expanded_assets/v0.1.3 \
  "modelinspect[desktop,model,torch]==0.1.3"
```

This installs two commands:

- `modelinspect-desktop` opens the app in its own window (macOS and Windows). On Linux, see below.
- `mi` is the command line. `mi --help` lists what it does.

The download is large, about 1 to 3 GB, almost all of it PyTorch.

**Without uv**, use Python 3.11 or later in a virtual environment:

```bash
python3 -m venv ~/.modelinspect
~/.modelinspect/bin/pip install \
  --find-links https://github.com/dw425/modelinspect-releases/releases/expanded_assets/v0.1.3 \
  "modelinspect[desktop,model,torch]==0.1.3"
~/.modelinspect/bin/modelinspect-desktop
```

On Windows the commands are in `%USERPROFILE%\.modelinspect\Scripts\`.

**Linux:** the app's window needs GTK and WebKitGTK from your system (on Debian or Ubuntu:
`sudo apt install python3-gi gir1.2-webkit2-4.1`), plus the `desktop-linux` extra. Without them,
use the VS Code extension, or install without the `desktop` extra:
`modelinspect-desktop` then prints a one-time link to open the app in your browser.

## Models

A Hugging Face model id or folder (run with PyTorch), an Ollama tag, or a hosted API model. Models
are downloaded by you, from their own sources, under their own licences.

## Checking the download

Each release lists `SHA256SUMS` for its files. To check by hand:

```bash
sha256sum -c SHA256SUMS      # macOS: shasum -a 256 -c SHA256SUMS
```

The VS Code extension checks every file it downloads against the digests built into it, and refuses
a file that differs.

## Releases

- **0.1.3**: the runtime's PURPLE component, which Stanchion uses, now restores its lockdown tiers
  after a restart from its verified audit log. It also treats canary probes that fail in transport
  as failures, not as model behaviour. The desktop app and the CLI views are unchanged, and
  qualification records from 0.1.0 load unchanged.
- **0.1.0**: the first Public Preview.

## Status

Public Preview. Tested on macOS (Apple silicon) and Linux (Debian, arm64). Not yet tested on Windows.
There is no signed desktop installer yet; it will be added to the releases when it is.

ModelInspect is a research and qualification tool. Behaviour-based identification works: 87.1%
against 2.6% chance, from 60-answer windows. Identification from correctness alone is barely above
chance: 0.388 against 0.341. Whether a quantized build can be told apart from its full-precision
weights is untested.

## Licence

Proprietary, free to use. See [LICENSE](LICENSE). Copyright (c) 2026 Stanchion AI.

Questions and access: [research.stanchionai.com](https://research.stanchionai.com).
