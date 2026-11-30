# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-11-30 · catalog size: Vision: 568 · Speech: 564 · LLM Indonesia: 897 · [today's report](reports/2026/11/2026-11-30.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 61 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [nari-labs/Qwen3.8-27B-NariQ-GGUF](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF) | image-text-to-text | – | apache-2.0 | 324 | 43.9k | 2026-11-20 |
| [llamaindex/OCRia-1](https://huggingface.co/llamaindex/OCRia-1) | image-text-to-text | 5.17B | other | 225 | 1.8k | 2026-11-13 |
| [DavidAU/Inkling-2-Mini-26B-Heretic-Uncensored-Turbo-Brilliance-50X-V2-AGI-NEO-GGUF](https://huggingface.co/DavidAU/Inkling-2-Mini-26B-Heretic-Uncensored-Turbo-Brilliance-50X-V2-AGI-NEO-GGUF) | image-text-to-text | – | apache-2.0 | 87 | 56.5k | 2026-11-23 |
| [SC117/Inkling-2-Mini-abliterated-Strata](https://huggingface.co/SC117/Inkling-2-Mini-abliterated-Strata) | image-text-to-text | – | apache-2.0 | 85 | 1.8k | 2026-11-22 |
| [migtissera/Tess-4.5-26B-A3B](https://huggingface.co/migtissera/Tess-4.5-26B-A3B) | image-text-to-text | 26.39B | apache-2.0 | 78 | 308 | 2026-11-27 |
| [prism-ml/Ternary-Bonsai-2.5-27B-mlx-2bit](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-mlx-2bit) | image-text-to-text | 27.36B | apache-2.0 | 74 | 9.5k | 2026-11-24 |
| [orcarouter/Inkling-2-Mini-abliterated](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated) | image-text-to-text | 26.39B | apache-2.0 | 38 | 423 | 2026-11-23 |
| [loom-fun/unsloth-Inkling-2-Mini-loom](https://huggingface.co/loom-fun/unsloth-Inkling-2-Mini-loom) | image-text-to-text | – | apache-2.0 | 36 | 0 | 2026-11-21 |
| [sergiogmn/Inkling-2-Mini-Cyber-GGUF](https://huggingface.co/sergiogmn/Inkling-2-Mini-Cyber-GGUF) | image-text-to-text | – | apache-2.0 | 35 | 24.9k | 2026-11-26 |
| [Mia-AiLab/GLM-5.3-Flash-DERISKED-Cyber-EXL3-4bpw](https://huggingface.co/Mia-AiLab/GLM-5.3-Flash-DERISKED-Cyber-EXL3-4bpw) | image-text-to-text | 87.81B | other | 35 | 232 | 2026-11-27 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 74 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [LoyalAI/Underdog-Woof](https://huggingface.co/LoyalAI/Underdog-Woof) | text-to-speech | – | other | 276 | 4 | 2026-11-05 |
| [adventists-ai/Sophon-Realtime-v1](https://huggingface.co/adventists-ai/Sophon-Realtime-v1) | audio-to-audio | – | apache-2.0 | 265 | 84 | 2026-11-07 |
| [StudioYebisu-ship-it/Drama-3-Japanese-speech-cpp-gguf](https://huggingface.co/StudioYebisu-ship-it/Drama-3-Japanese-speech-cpp-gguf) | text-to-speech | – | other | 104 | 81.4k | 2026-11-23 |
| [ai-sage/GigaAM-v4](https://huggingface.co/ai-sage/GigaAM-v4) | automatic-speech-recognition | 0.24B | mit | 103 | 3.4k | 2026-11-26 |
| [adventists-ai/Sophon-Realtime-4B-Flash](https://huggingface.co/adventists-ai/Sophon-Realtime-4B-Flash) | audio-to-audio | – | apache-2.0 | 40 | 1.1k | 2026-11-16 |
| [mehdi-hf/tiny-ava](https://huggingface.co/mehdi-hf/tiny-ava) | text-to-speech | – | cc-by-4.0 | 34 | 464 | 2026-11-23 |
| [ai-sage/GigaAM-Multilingual-v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2) | automatic-speech-recognition | 0.78B | mit | 31 | 1.5k | 2026-11-26 |
| [oruk/oruk-fourier-2b](https://huggingface.co/oruk/oruk-fourier-2b) | automatic-speech-recognition | 2.04B | cc-by-nc-4.0 | 24 | 3.9k | 2026-11-20 |
| [Trelis/egyptian-arabic-tts-research](https://huggingface.co/Trelis/egyptian-arabic-tts-research) | text-to-speech | 2.29B | cc-by-nc-4.0 | 17 | 179 | 2026-11-24 |
| [islomov/gapi-uz-gapiring-v1](https://huggingface.co/islomov/gapi-uz-gapiring-v1) | text-to-speech | – | cc-by-4.0 | 17 | 0 | 2026-11-23 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 88 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [huihui-ai/Huihui-Mistral-Large-4-1T-A52B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Mistral-Large-4-1T-A52B-abliterated-GGUF) | gguf | – | mit | 23 | 1.1k | 2026-11-25 |
| [vaultpls/LFM3-1.7B-Looped](https://huggingface.co/vaultpls/LFM3-1.7B-Looped) | text-generation | 1.97B | other | 17 | 1.2k | 2026-11-27 |
| [Rosa-AI/Hips1.0-0.8B](https://huggingface.co/Rosa-AI/Hips1.0-0.8B) | text-generation | 0.75B | other | 3 | 233 | 2026-11-20 |
| [mradermacher/LFM3-1.7B-Looped-GGUF](https://huggingface.co/mradermacher/LFM3-1.7B-Looped-GGUF) | gguf | – | other | 2 | 736 | 2026-11-27 |
| [vaultpls/LFM3-1.7B-Looped-Distilled](https://huggingface.co/vaultpls/LFM3-1.7B-Looped-Distilled) | text-generation | 1.97B | other | 2 | 0 | 2026-11-29 |
| [afridahmed/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF](https://huggingface.co/afridahmed/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF) | image-text-to-text | – | apache-2.0 | 1 | 2.5k | 2026-11-27 |
| [Narik67/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF](https://huggingface.co/Narik67/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF) | image-text-to-text | – | apache-2.0 | 1 | 2.3k | 2026-11-24 |
| [mradermacher/Bielik-11B-v3.2-Instruct-ungated-i1-GGUF](https://huggingface.co/mradermacher/Bielik-11B-v3.2-Instruct-ungated-i1-GGUF) | gguf | – | apache-2.0 | 1 | 836 | 2026-11-27 |
| [lensetek/asadeltek-indo-tax-moe-5b](https://huggingface.co/lensetek/asadeltek-indo-tax-moe-5b) | text-generation | – | apache-2.0 | 1 | 503 | 2026-11-26 |
| [Trentz/IndoLM-L-v0.1-Instruct](https://huggingface.co/Trentz/IndoLM-L-v0.1-Instruct) | text-generation | 0.15B | cc-by-sa-4.0 | 1 | 264 | 2026-11-29 |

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
