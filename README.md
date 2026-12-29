# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-12-29 · catalog size: Vision: 923 · Speech: 943 · LLM Indonesia: 1432 · [today's report](reports/2026/12/2026-12-29.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 79 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [inclusionAI/Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | image-text-to-text | 564.47B | mit | 549 | 4.1k | 2026-12-24 |
| [tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | image-text-to-text | 220.26B | other | 548 | 8.0k | 2026-12-22 |
| [ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | image-text-to-text | – | mit | 445 | 2.7M | 2026-12-22 |
| [ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | image-text-to-text | – | other | 387 | 728.0k | 2026-12-24 |
| [aimlapi/Muse-Glimmer-1.5-30B-Uncensored-Abliterated](https://huggingface.co/aimlapi/Muse-Glimmer-1.5-30B-Uncensored-Abliterated) | image-text-to-text | – | apache-2.0 | 338 | 545.0k | 2026-12-19 |
| [Eas00000n/RepressedMouse](https://huggingface.co/Eas00000n/RepressedMouse) | image-text-to-text | 11.96B | apache-2.0 | 315 | 237.4k | 2026-12-23 |
| [inclusionAI/Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) | image-text-to-text | 56.82B | apache-2.0 | 277 | 6.5k | 2026-12-22 |
| [oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF) | image-text-to-text | – | apache-2.0 | 250 | 100.6k | 2026-12-22 |
| [inclusionAI/Agent-Venus-125BA6B](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B) | image-text-to-text | 180B | other | 224 | 4.0k | 2026-12-22 |
| [davidondrej/DeepSeek-V4.1-Flash-1214-Cloudroom-GGUF](https://huggingface.co/davidondrej/DeepSeek-V4.1-Flash-1214-Cloudroom-GGUF) | image-text-to-text | – | mit | 203 | 269.7k | 2026-12-21 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 81 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | text-to-speech | – | other | 649 | 11.7k | 2026-12-15 |
| [bgub/pokka](https://huggingface.co/bgub/pokka) | text-to-speech | – | apache-2.0 | 212 | 0 | 2026-12-11 |
| [Aratako/Drama-3-Japanese-v2](https://huggingface.co/Aratako/Drama-3-Japanese-v2) | text-to-speech | 35.9B | other | 106 | 659 | 2026-12-27 |
| [facebook/stem-fission](https://huggingface.co/facebook/stem-fission) | audio-to-audio | – | mit | 67 | 0 | 2026-12-24 |
| [BananaPeelLabs/peel-listen-1](https://huggingface.co/BananaPeelLabs/peel-listen-1) | automatic-speech-recognition | – | apache-2.0 | 51 | 33 | 2026-12-28 |
| [SakanaAI/longtail-tts](https://huggingface.co/SakanaAI/longtail-tts) | text-to-speech | 1.92B | other | 43 | 532 | 2026-12-23 |
| [anandh8x/ATD-Nano](https://huggingface.co/anandh8x/ATD-Nano) | voice-activity-detection | – | apache-2.0 | 16 | 0 | 2026-12-27 |
| [audarai/Audar-ASR-V2-Edge](https://huggingface.co/audarai/Audar-ASR-V2-Edge) | automatic-speech-recognition | – | other | 16 | 0 | 2026-12-17 |
| [jasperketon3/stem-fission-mlx](https://huggingface.co/jasperketon3/stem-fission-mlx) | audio-to-audio | – | mit | 16 | 0 | 2026-12-29 |
| [dots-studio/dots.scribe-mini](https://huggingface.co/dots-studio/dots.scribe-mini) | automatic-speech-recognition | 2.35B | apache-2.0 | 14 | 798 | 2026-12-23 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 127 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [mradermacher/Total-Recall-8B-GGUF](https://huggingface.co/mradermacher/Total-Recall-8B-GGUF) | gguf | – | other | 12 | 3.6k | 2026-12-23 |
| [spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored](https://huggingface.co/spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored) | image-text-to-text | – | other | 9 | 303 | 2026-12-21 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACSI](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACSI) | image-text-to-text | – | other | 4 | 150 | 2026-12-21 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACI](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACI) | image-text-to-text | – | other | 4 | 60 | 2026-12-21 |
| [VeryBoringDataCo/NemoChonk-Nano-95B-A7B-Preview-oQ2.7e-mtp](https://huggingface.co/VeryBoringDataCo/NemoChonk-Nano-95B-A7B-Preview-oQ2.7e-mtp) | image-text-to-text | 100.16B | other | 3 | 187 | 2026-12-20 |
| [VeryBoringDataCo/NemoChonk-Nano-95B-A7B-Preview-oQ2.5e-mtp](https://huggingface.co/VeryBoringDataCo/NemoChonk-Nano-95B-A7B-Preview-oQ2.5e-mtp) | image-text-to-text | 100.16B | other | 2 | 188 | 2026-12-20 |
| [omegalyss/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF](https://huggingface.co/omegalyss/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF) | image-text-to-text | – | apache-2.0 | 1 | 3.6k | 2026-12-25 |
| [Maani/ARN-LFM3-1.7B](https://huggingface.co/Maani/ARN-LFM3-1.7B) | text-generation | – | other | 1 | 1.3k | 2026-12-21 |
| [luapy/Sailor2-1B-Chat-Q4_K_M-GGUF](https://huggingface.co/luapy/Sailor2-1B-Chat-Q4_K_M-GGUF) | text-generation | – | apache-2.0 | 1 | 468 | 2026-12-24 |
| [Youssofal/Mistral-5-Nano-MTPLX-Optimized-Speed](https://huggingface.co/Youssofal/Mistral-5-Nano-MTPLX-Optimized-Speed) | image-text-to-text | 53.41B | other | 1 | 280 | 2026-12-26 |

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
