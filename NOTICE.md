# Third-party software and models

Endeavor Local Agent contains the software below. Each part stays under its own licence, which the EULA does not limit. The full texts of the Python packages are in the app, in the `*.dist-info` folders under `Contents/Resources/ela/python/`; the other texts are in `Contents/Resources/ela/licenses/`.

## Programs

| Part | Licence | Source |
|---|---|---|
| FFmpeg 8.1 (`ffmpeg`, `ffprobe`), unmodified, built without GPL parts | LGPL 2.1 or later | <https://ffmpeg.org/releases/ffmpeg-8.1.tar.xz> |
| OpenCV 5.1 (`opencv-python`), with FFmpeg libraries built without GPL parts, unmodified | Apache 2.0; FFmpeg: LGPL 2.1 or later | <https://github.com/opencv/opencv-python> |
| ripgrep (`rg`) | MIT or Unlicense | <https://github.com/BurntSushi/ripgrep> |
| audio.cpp 0.9.7 (`audiocpp_cli`), includes ggml (MIT) | Apache 2.0 | <https://github.com/0xShug0/audio.cpp> |
| Python 3.11 (python-build-standalone) | PSF 2.0 | <https://github.com/astral-sh/python-build-standalone> |
| MLX, mlx-vlm, mlx-audio, mlx-whisper | MIT | <https://github.com/ml-explore/mlx> |
| AiiStream Q4 by apirathaiya, modified (SSD Stream) | Apache 2.0 | <https://github.com/apirathaiya/aiistream-q4> |
| MCP-RagDoc and MCP-ImageGen (`servers/`), parts of RagDoc from pdfctx by Stanislav Verbytskyi (`servers/ragdoc/THIRD_PARTY_NOTICES.md`) | MIT | <https://github.com/halochamp> |
| PDFium (`pypdfium2`) | BSD-3-Clause, Apache 2.0 | <https://pdfium.googlesource.com/pdfium> |
| mflux 0.24 | MIT | <https://github.com/filipstrand/mflux> |
| Thai fonts of the picture templates (Kanit, Sarabun, Prompt, Mitr, Itim, Charm and others) | SIL Open Font License 1.1 (`servers/imagegen/text_templates/fonts/OFL-*.txt`) | <https://fonts.google.com> |
| Tauri and Rust libraries | MIT, Apache 2.0, MPL 2.0 and others (`licenses/rust.txt`) | <https://crates.io> |
| marked, highlight.js, DOMPurify | MIT, BSD-3-Clause, Apache 2.0 or MPL 2.0 | <https://www.npmjs.com> |

The LGPL Python package python-telegram-bot is in the app as unmodified source files and can be replaced by the user.

To build the same FFmpeg: unpack the source above and run `./configure --disable-autodetect --enable-videotoolbox --enable-audiotoolbox --enable-securetransport --enable-zlib --disable-doc --disable-ffplay --disable-debug`, then `make`.

## Models inside the app

| Model | Licence | Credit |
|---|---|---|
| OpenThai2.1-OCR-Text | Apache 2.0 | iApp Technology |
| OpenThai2.1-ASR-Edge | OpenThai Community License 1.0 | iApp Technology |
| PoopeyASR-50M | CC BY-SA 4.0 (weights), Apache 2.0 (code) | Paxa PoopeyASR by Paxa Labs |
| paraphrase-multilingual-MiniLM-L12-v2 | Apache 2.0 | sentence-transformers |

## Models the user downloads

They are not part of the app. The terms are those of the publisher at the time of the download.

| Model | Licence | Note |
|---|---|---|
| Qwen4 35B, Qwen3.6 35B, Qwen3.5 9B, Qwen3.5 2B | Apache 2.0 | |
| Qwen3.8 Flash-Next | Qwen Community License 1.0 | Commercial use in an AI work assistant business needs a licence from Qwen |
| Mistral 5 Nano 95B | Mistral 5 Ecosystem Open-Weight License | Separate licence needed for Model as a Service, or above USD 1 billion revenue |
| Whisper large-v3-turbo | MIT | OpenAI |
| OmniVoice | CC-BY-NC | No commercial use |
| Qwen Image 2.1 (4-bit by mlx-community), Qwen-Image-2.1-Lightning by lightx2v | Qwen Research License | No commercial use |
| paraphrase-multilingual-MiniLM-L12-v2, full weights | Apache 2.0 | sentence-transformers |
| Drama-3 Thai Max and Turbo | Fish Audio Community License 1.0 | **Built with Fish Audio**. Commercial use is free below USD 500,000 yearly revenue |
