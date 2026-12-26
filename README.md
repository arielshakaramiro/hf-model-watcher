# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-12-26 · catalog size: Vision: 895 · Speech: 896 · LLM Indonesia: 1386 · [today's report](reports/2026/12/2026-12-26.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 85 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [nokeepai/Qwen4-35B-A3B-Unbound](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound) | image-text-to-text | 56.82B | apache-2.0 | 510 | 9.2k | 2026-12-05 |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | image-text-to-text | – | apache-2.0 | 479 | 737.1k | 2026-12-21 |
| [tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | image-text-to-text | 220.26B | other | 363 | 3.0k | 2026-12-22 |
| [ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | image-text-to-text | – | mit | 265 | 1.2M | 2026-12-22 |
| [aimlapi/Muse-Glimmer-1.5-30B-Uncensored-Abliterated](https://huggingface.co/aimlapi/Muse-Glimmer-1.5-30B-Uncensored-Abliterated) | image-text-to-text | – | apache-2.0 | 252 | 306.3k | 2026-12-19 |
| [inclusionAI/Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | image-text-to-text | 564.47B | mit | 248 | 0 | 2026-12-24 |
| [strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata](https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata) | image-text-to-text | – | other | 228 | 0 | 2026-12-18 |
| [ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | image-text-to-text | – | other | 193 | 114.5k | 2026-12-24 |
| [Eas00000n/RepressedMouse](https://huggingface.co/Eas00000n/RepressedMouse) | image-text-to-text | 11.96B | apache-2.0 | 185 | 141.9k | 2026-12-23 |
| [florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt](https://huggingface.co/florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt) | image-text-to-text | – | apache-2.0 | 123 | 289.5k | 2026-12-20 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 61 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | text-to-speech | – | other | 280 | 5.7k | 2026-12-15 |
| [bgub/pokka](https://huggingface.co/bgub/pokka) | text-to-speech | – | apache-2.0 | 64 | 0 | 2026-12-11 |
| [inworld/voice-isolator-v1.5](https://huggingface.co/inworld/voice-isolator-v1.5) | audio-to-audio | – | apache-2.0 | 40 | 3.6k | 2026-12-22 |
| [SebastianBodza/Kartoffel-TinyVoca-Small](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small) | text-to-speech | 0.01B | cc-by-4.0 | 31 | 1.5k | 2026-12-17 |
| [SebastianBodza/Kartoffel-TinyVoca-Nano](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano) | text-to-speech | 0.01B | cc-by-4.0 | 26 | 1.2k | 2026-12-16 |
| [SakanaAI/longtail-tts](https://huggingface.co/SakanaAI/longtail-tts) | text-to-speech | 1.92B | other | 25 | 221 | 2026-12-23 |
| [audarai/Audar-ASR-V2-Edge](https://huggingface.co/audarai/Audar-ASR-V2-Edge) | automatic-speech-recognition | – | other | 15 | 0 | 2026-12-17 |
| [dots-studio/dots.scribe-mini](https://huggingface.co/dots-studio/dots.scribe-mini) | automatic-speech-recognition | 2.35B | apache-2.0 | 13 | 492 | 2026-12-23 |
| [simulacra-inc/chibi-tts](https://huggingface.co/simulacra-inc/chibi-tts) | text-to-speech | 0B | apache-2.0 | 11 | 37.3k | 2026-12-19 |
| [semfence/pingo-ptbr-edge](https://huggingface.co/semfence/pingo-ptbr-edge) | text-to-speech | – | cc-by-4.0 | 11 | 0 | 2026-11-24 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 133 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [DavidAU/NemoChonk-Nano-95B-A7B-Heretic-Uncensored-Turbo-Brilliance-V2.0-200x-GGUF](https://huggingface.co/DavidAU/NemoChonk-Nano-95B-A7B-Heretic-Uncensored-Turbo-Brilliance-V2.0-200x-GGUF) | image-text-to-text | – | other | 19 | 13.0k | 2026-12-21 |
| [mradermacher/Total-Recall-8B-GGUF](https://huggingface.co/mradermacher/Total-Recall-8B-GGUF) | gguf | – | other | 11 | 1.8k | 2026-12-23 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACSI](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACSI) | image-text-to-text | – | other | 4 | 78 | 2026-12-21 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACI](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACI) | image-text-to-text | – | other | 4 | 60 | 2026-12-21 |
| [KeyAI-LLM/NemoChonk-Nano-95B-A7B-Abliterated-oQ4e-mtp](https://huggingface.co/KeyAI-LLM/NemoChonk-Nano-95B-A7B-Abliterated-oQ4e-mtp) | image-text-to-text | 100.16B | other | 3 | 427 | 2026-12-19 |
| [KeyAI-LLM/NemoChonk-Nano-95B-A7B-Abliterated-oQ3.5e-mtp](https://huggingface.co/KeyAI-LLM/NemoChonk-Nano-95B-A7B-Abliterated-oQ3.5e-mtp) | image-text-to-text | 100.16B | other | 3 | 368 | 2026-12-19 |
| [KeyAI-LLM/NemoChonk-Nano-95B-A7B-Abliterated-oQ3e-mtp](https://huggingface.co/KeyAI-LLM/NemoChonk-Nano-95B-A7B-Abliterated-oQ3e-mtp) | image-text-to-text | 100.16B | other | 3 | 291 | 2026-12-19 |
| [VeryBoringDataCo/NemoChonk-Nano-95B-A7B-Preview-oQ2.7e-mtp](https://huggingface.co/VeryBoringDataCo/NemoChonk-Nano-95B-A7B-Preview-oQ2.7e-mtp) | image-text-to-text | 100.16B | other | 3 | 149 | 2026-12-20 |
| [mrsirg97-rgb/NemoChonk-Nano-95B-A7B-Preview-liberated-kl3](https://huggingface.co/mrsirg97-rgb/NemoChonk-Nano-95B-A7B-Preview-liberated-kl3) | image-text-to-text | – | other | 3 | 59 | 2026-12-19 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ASI](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ASI) | image-text-to-text | – | other | 3 | 26 | 2026-12-21 |

[Full catalog →](catalog/llm-indonesia.csv)

<!-- WATCHER_END -->

## How it works

```
Hugging Face Hub API ──► per-category query ──► noise filter ──► catalog/*.csv + reports/ + README
```

1. **Query.** Vision and Speech are fetched per task (e.g. `object-detection`, `automatic-speech-recognition`), sorted by trending score. LLM Indonesia is fetched by the language tag `id`, sorted by creation date.
2. **Filter.** A model is kept only if it was created in the last 30 days and its name doesn't look like a throwaway upload (`test`, `demo`, `checkpoint-500`, `tugas`, ...). Vision and Speech also require early traction (at least 3 likes or 500 downloads), because hundreds of experimental fine-tunes are uploaded every day. LLM Indonesia keeps everything, since the language is small enough to track in full.
3. **Catalog.** New models are appended with the date they were first seen. Likes and downloads are refreshed while a model stays in the feed.
4. **Report.** `reports/YYYY/MM/YYYY-MM-DD.md` lists that day's additions, sorted by likes.

If nothing new passes the filters, no file changes and no commit is made.

## Catalog format

`catalog/vision.csv`, `catalog/speech.csv`, `catalog/llm-indonesia.csv`:

| Column | Meaning |
|--------|---------|
| `model_id` | Hub repo id, e.g. `org/model-name` |
| `author` | Organization or user |
| `task` | Pipeline tag (`gguf` for GGUF uploads without one) |
| `library` | `transformers`, `gguf`, `peft`, ... |
| `params_b` | Parameter count in billions (when the repo has safetensors metadata) |
| `license` | From the repo's license tag |
| `base_model` | The model it was fine-tuned or quantized from, if declared |
| `languages` | Language tags on the repo |
| `created_at` / `first_seen` | Repo creation date / date this watcher caught it |
| `likes` / `downloads` | Popularity at last refresh |

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/arielshakaramiro/hf-model-watcher/main/catalog/llm-indonesia.csv")
df.sort_values("likes", ascending=False).head(20)
```

## Setup

1. Push this repository to GitHub.
2. Optional: add a Hugging Face read token as the secret `HF_TOKEN` (**Settings → Secrets and variables → Actions**) for higher API rate limits. It works without one.
3. **Actions → Daily Model Watch → Run workflow** to trigger the first run.

## Run locally

```bash
pip install -r requirements.txt
python watcher.py
```

## Customize

Everything lives in `config.json`:

- Add a category by adding an entry under `categories`. For a language category set `language` (e.g. `"ms"` for Malay, `"jv"` for Javanese); otherwise list `pipeline_tags`.
- `min_likes` / `min_downloads`: the traction filter (a model passes if it meets either). Set both to `0` to keep everything.
- `max_age_days`: how recent a model must be.
- `exclude_name_patterns`: regular expressions for names to skip.

## License

MIT. Model metadata comes from the public [Hugging Face Hub API](https://huggingface.co/docs/hub); each model keeps its own license.
