# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-12-21 · catalog size: Vision: 829 · Speech: 852 · LLM Indonesia: 1292 · [today's report](reports/2026/12/2026-12-21.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 79 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | image-text-to-text | – | other | 2.0k | 20.5k | 2026-12-16 |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | image-text-to-text | 29.78B | apache-2.0 | 1.2k | 14.9k | 2026-12-10 |
| [mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | image-text-to-text | – | other | 761 | 5.5k | 2026-12-16 |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | image-text-to-text | – | apache-2.0 | 570 | 648.8k | 2026-12-18 |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | image-text-to-text | – | apache-2.0 | 515 | 950.7k | 2026-12-18 |
| [Sandflow/dust-research-v1-9b](https://huggingface.co/Sandflow/dust-research-v1-9b) | image-text-to-text | 9.41B | cc-by-nc-4.0 | 435 | 3.6k | 2026-12-04 |
| [Maincode/Matilda-Quokka-1-40B](https://huggingface.co/Maincode/Matilda-Quokka-1-40B) | image-text-to-text | 39.56B | apache-2.0 | 409 | 2.7k | 2026-12-14 |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | image-text-to-text | – | apache-2.0 | 290 | 600.9k | 2026-12-10 |
| [Mia-AiLab/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw](https://huggingface.co/Mia-AiLab/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw) | image-text-to-text | 106.38B | mit | 283 | 8.0k | 2026-12-14 |
| [HauhauCS/Qwen4-35B-A3B-Uncensored-HauhauCS-Balanced](https://huggingface.co/HauhauCS/Qwen4-35B-A3B-Uncensored-HauhauCS-Balanced) | image-text-to-text | – | apache-2.0 | 221 | 567.8k | 2026-12-15 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 105 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2) | text-to-speech | 1.1B | apache-2.0 | 375 | 5.2k | 2026-12-16 |
| [facebook/DeFormer](https://huggingface.co/facebook/DeFormer) | audio-to-audio | – | cc-by-nc-4.0 | 193 | 0 | 2026-12-01 |
| [gradium/phonon-4.5m-en-9voices](https://huggingface.co/gradium/phonon-4.5m-en-9voices) | text-to-speech | 0.01B | cc-by-nc-4.0 | 45 | 2.8k | 2026-12-14 |
| [kkcc-x/Alice-Live](https://huggingface.co/kkcc-x/Alice-Live) | text-to-speech | – | other | 45 | 1.3k | 2026-12-13 |
| [gradium/phonon-13.3m-en](https://huggingface.co/gradium/phonon-13.3m-en) | text-to-speech | 0.02B | cc-by-nc-4.0 | 43 | 2.6k | 2026-12-14 |
| [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) | automatic-speech-recognition | – | gpl-3.0 | 36 | 0 | 2026-12-17 |
| [third-intelligence/Haas-ja-v1.5](https://huggingface.co/third-intelligence/Haas-ja-v1.5) | automatic-speech-recognition | – | apache-2.0 | 34 | 2.6k | 2026-12-11 |
| [FeanorLabs/Kirinki-110M](https://huggingface.co/FeanorLabs/Kirinki-110M) | automatic-speech-recognition | – | cc-by-4.0 | 29 | 3 | 2026-12-18 |
| [SebastianBodza/Kartoffel-TinyVoca-v0.4](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-v0.4) | text-to-speech | – | cc-by-4.0 | 28 | 575 | 2026-12-17 |
| [SebastianBodza/Kartoffel-TinyVoca](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca) | text-to-speech | 0.01B | cc-by-4.0 | 26 | 558 | 2026-12-16 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 155 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | image-text-to-text | – | other | 2.0k | 20.5k | 2026-12-16 |
| [mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | image-text-to-text | – | other | 761 | 5.5k | 2026-12-16 |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | gguf | – | other | 356 | 1.6M | 2026-12-18 |
| [turboderp/NemoChonk-Nano-95B-A7B-Preview-exl3](https://huggingface.co/turboderp/NemoChonk-Nano-95B-A7B-Preview-exl3) | image-text-to-text | – | other | 25 | 252 | 2026-12-18 |
| [DavidAU/Qwen4-35B-A3B-Dystopia-UNCENSORED-Turbo-Brilliance-2.0-200x](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Dystopia-UNCENSORED-Turbo-Brilliance-2.0-200x) | image-text-to-text | 56.82B | apache-2.0 | 19 | 0 | 2026-12-17 |
| [synthetic0x/NemoChonk-Nano-95B-A7B-Heretic-GGUF](https://huggingface.co/synthetic0x/NemoChonk-Nano-95B-A7B-Heretic-GGUF) | image-text-to-text | – | other | 14 | 67.0k | 2026-12-18 |
| [synthetic0x/NemoChonk-Nano-95B-A7B-Heretic](https://huggingface.co/synthetic0x/NemoChonk-Nano-95B-A7B-Heretic) | image-text-to-text | – | other | 8 | 243 | 2026-12-18 |
| [botdevhq/Mistral-5-Nano-95B-MLX-Lossless](https://huggingface.co/botdevhq/Mistral-5-Nano-95B-MLX-Lossless) | text-generation | 100.16B | other | 5 | 3.9k | 2026-12-18 |
| [KeyAI-LLM/NemoChonk-Nano-95B-A7B-Abliterated-oQ3.5e-mtp](https://huggingface.co/KeyAI-LLM/NemoChonk-Nano-95B-A7B-Abliterated-oQ3.5e-mtp) | image-text-to-text | 100.16B | other | 3 | 148 | 2026-12-19 |
| [MaklukGabut/GabutGPT-v2](https://huggingface.co/MaklukGabut/GabutGPT-v2) | text-generation | 0.02B | – | 3 | 0 | 2026-12-13 |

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
