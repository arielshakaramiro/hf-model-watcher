# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-12-02 · catalog size: Vision: 588 · Speech: 574 · LLM Indonesia: 910 · [today's report](reports/2026/12/2026-12-02.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 63 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | image-text-to-text | 3.34B | mit | 643 | 206 | 2026-11-25 |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | image-text-to-text | 2.68B | apache-2.0 | 222 | 602 | 2026-11-23 |
| [harness-hub/Inkling-2-Mini-pi-adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted) | image-text-to-text | – | apache-2.0 | 147 | 261 | 2026-11-30 |
| [caveman-so/caveling-2-mini](https://huggingface.co/caveman-so/caveling-2-mini) | image-text-to-text | 26.39B | apache-2.0 | 97 | 400 | 2026-11-29 |
| [migtissera/Tess-4.5-26B-A3B](https://huggingface.co/migtissera/Tess-4.5-26B-A3B) | image-text-to-text | 26.39B | apache-2.0 | 85 | 572 | 2026-11-27 |
| [Abiray/Inkling-2-Mini-Unbound-Uncensored-v3.1-GSQ-RCO-GGUF](https://huggingface.co/Abiray/Inkling-2-Mini-Unbound-Uncensored-v3.1-GSQ-RCO-GGUF) | image-text-to-text | – | apache-2.0 | 65 | 16.0k | 2026-11-29 |
| [harness-hub/Inkling-2-Mini-pi-adapted-preview](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted-preview) | image-text-to-text | – | apache-2.0 | 59 | 283 | 2026-11-27 |
| [migtissera/Tess-4.5-26B-A3B-GGUF](https://huggingface.co/migtissera/Tess-4.5-26B-A3B-GGUF) | image-text-to-text | – | apache-2.0 | 58 | 11.5k | 2026-11-27 |
| [oracomputing/Inkling-2-Mini-Ora-GGUF](https://huggingface.co/oracomputing/Inkling-2-Mini-Ora-GGUF) | image-text-to-text | – | apache-2.0 | 55 | 0 | 2026-11-30 |
| [Mia-AiLab/GLM-5.3-Flash-DERISKED-Cyber-EXL3-4bpw](https://huggingface.co/Mia-AiLab/GLM-5.3-Flash-DERISKED-Cyber-EXL3-4bpw) | image-text-to-text | 87.81B | other | 41 | 463 | 2026-11-27 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 63 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [LoyalAI/Underdog-Woof](https://huggingface.co/LoyalAI/Underdog-Woof) | text-to-speech | – | other | 276 | 4 | 2026-11-05 |
| [ai-sage/GigaAM-v4](https://huggingface.co/ai-sage/GigaAM-v4) | automatic-speech-recognition | 0.24B | mit | 150 | 6.2k | 2026-11-26 |
| [RightNowAI/duplex-v0](https://huggingface.co/RightNowAI/duplex-v0) | audio-to-audio | – | apache-2.0 | 104 | 68 | 2026-11-30 |
| [ai-sage/GigaAM-Multilingual-v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2) | automatic-speech-recognition | 0.78B | mit | 60 | 9.8k | 2026-11-26 |
| [ishiki-labs/ishiki-asr-1.0](https://huggingface.co/ishiki-labs/ishiki-asr-1.0) | automatic-speech-recognition | 13.31B | cc-by-4.0 | 21 | 423 | 2026-11-22 |
| [Trelis/egyptian-arabic-tts-research](https://huggingface.co/Trelis/egyptian-arabic-tts-research) | text-to-speech | 2.29B | cc-by-nc-4.0 | 18 | 259 | 2026-11-24 |
| [jaykwok/MOSS-Transcribe-Diarize-JA-NSFW](https://huggingface.co/jaykwok/MOSS-Transcribe-Diarize-JA-NSFW) | automatic-speech-recognition | 0.91B | apache-2.0 | 16 | 254 | 2026-11-29 |
| [LoyalAI/Underdog-Woof-Japanese](https://huggingface.co/LoyalAI/Underdog-Woof-Japanese) | text-to-speech | – | other | 16 | 0 | 2026-11-10 |
| [ai-sage/GigaEdge-Models](https://huggingface.co/ai-sage/GigaEdge-Models) | text-to-speech | – | mit | 13 | 42 | 2026-11-25 |
| [YatharthS/VelvetVoice](https://huggingface.co/YatharthS/VelvetVoice) | text-to-speech | – | cc-by-4.0 | 12 | 317 | 2026-11-28 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 96 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [vaultpls/LFM3-1.7B-Looped](https://huggingface.co/vaultpls/LFM3-1.7B-Looped) | text-generation | 1.97B | other | 21 | 2.5k | 2026-11-27 |
| [Rosa-AI/Hips1.0-0.8B](https://huggingface.co/Rosa-AI/Hips1.0-0.8B) | text-generation | 0.75B | other | 3 | 233 | 2026-11-20 |
| [mradermacher/LFM3-1.7B-Looped-GGUF](https://huggingface.co/mradermacher/LFM3-1.7B-Looped-GGUF) | gguf | – | other | 2 | 1.9k | 2026-11-27 |
| [vaultpls/LFM3-1.7B-Looped-Distilled](https://huggingface.co/vaultpls/LFM3-1.7B-Looped-Distilled) | text-generation | 1.97B | other | 2 | 1.0k | 2026-11-29 |
| [Orvena/Orvena-1.1-4B](https://huggingface.co/Orvena/Orvena-1.1-4B) | image-text-to-text | 4.66B | apache-2.0 | 2 | 63 | 2026-11-25 |
| [afridahmed/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF](https://huggingface.co/afridahmed/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF) | image-text-to-text | – | apache-2.0 | 1 | 6.1k | 2026-11-27 |
| [Narik67/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF](https://huggingface.co/Narik67/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF) | image-text-to-text | – | apache-2.0 | 1 | 5.6k | 2026-11-24 |
| [IdanTayree/d1-2B-Desktop-OS-EN-HE-v4-GGUF](https://huggingface.co/IdanTayree/d1-2B-Desktop-OS-EN-HE-v4-GGUF) | image-text-to-text | – | other | 1 | 1.6k | 2026-11-25 |
| [mradermacher/Bielik-11B-v3.2-Instruct-ungated-i1-GGUF](https://huggingface.co/mradermacher/Bielik-11B-v3.2-Instruct-ungated-i1-GGUF) | gguf | – | apache-2.0 | 1 | 1.2k | 2026-11-27 |
| [ATOMIKMN/Qwen3.8-Flash-Next-Abliterated-Uncensored-Turbo-Brilliance-50x-Reasoning-Instruct-GSQ-RCO-GGUF](https://huggingface.co/ATOMIKMN/Qwen3.8-Flash-Next-Abliterated-Uncensored-Turbo-Brilliance-50x-Reasoning-Instruct-GSQ-RCO-GGUF) | image-text-to-text | – | apache-2.0 | 1 | 1.2k | 2026-11-26 |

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
