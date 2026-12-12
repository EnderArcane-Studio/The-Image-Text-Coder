# The-Image-Text-Coder-TITC

**TITC (The Image Text Coder)** is an experimental image-to-text encoding format designed to reduce text and tokenizer cost when representing images as plain text.

Current version: **0.2.0**

Upload the SKILL.md file so that the outputs can be understood by artificial intelligence.

**Note: Outputs were tested with ChatGPT, Grok, Gemini, Claude, Copilot, and Meta AI. Test success rates of the models are listed below.**

   * Gemini
    - Commentary test = Simple test successful, difficult test close.
    - Recreating the image = simple success, difficult failure

   * ChatGPT
    - Interpretation = very close
    - Recreating it successfully at difficulty level 2.

    * Claude
        - Interpretation = very close
        - Re-rendering = successful at both levels (used SVG and Python tools because there was no visual rendering model)

    * Grok
      - interpretation = close
      - Recreate = Successful in both cases.

    * Copilot
    - Interpretation = close
    Recreate = Successful in 2 cases
    Note: Since Copilot does not have any skill support, the md text is provided as a prompt.

    * Meta AI
     - Interpretation = complete success
     - Recreate = start in both cases
     Note: Since Meta AI does not have any skill support, the md text is provided as a prompt.

     **Although DeepSeek was subjected to testing, I was unable to test it myself due to login and limit issues; however, I recommend you try it.**
     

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
