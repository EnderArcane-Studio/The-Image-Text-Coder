# The-Image-Text-Coder-TITC

**TITC (The Image Text Coder)** is an experimental image-to-text encoding format designed to reduce text and tokenizer cost when representing images as plain text.

Current version: **0.2.0**

## Features

- Adaptive per-row encoding (RAW, RLE, PALETTE, REPEAT)
- Optional color quantization (lossy)
- Full encode + decode round-trip
- Configurable output dimensions and resize modes
- Python API
- Automated tests with pytest

## TITC/0.1 vs TITC/0.2

| | TITC/0.1 | TITC/0.2 |
|---|----------|----------|
| Header | `TITC/0.1` | `TITC/0.2` |
| Encoding | Always RAW hex pixels | Adaptive: RAW / RLE / PALETTE / REPEAT |
| Transform | none | `NONE` or `QUANTIZATION colors=N` |
| Decoder | not included | `decode_text` / `decode_file` |
| Typical size | larger | smaller on uniform/repeated content |

## Installation

```bash
git clone [https://github.com/EnderBrine03/Text-Image-Protocol-TIP.git](https://github.com/EnderBrine03/Text-Image-Protocol-TIP.git)
cd Text-Image-Protocol-TIP
pip install -r requirements.txt
