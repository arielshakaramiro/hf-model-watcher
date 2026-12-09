# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-12-09 · catalog size: Vision: 694 · Speech: 656 · LLM Indonesia: 1039 · [today's report](reports/2026/12/2026-12-09.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 106 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | image-text-to-text | 56.82B | apache-2.0 | 7.3k | 185.7k | 2026-12-03 |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | image-text-to-text | – | apache-2.0 | 2.8k | 19.7M | 2026-12-03 |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | image-text-to-text | – | apache-2.0 | 1.9k | 5.3M | 2026-12-04 |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | image-text-to-text | – | apache-2.0 | 1.2k | 1.6M | 2026-12-05 |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | image-text-to-text | 56.82B | apache-2.0 | 770 | 141.5k | 2026-12-03 |
| [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2) | image-text-to-text | 9.65B | apache-2.0 | 684 | 7.5k | 2026-12-02 |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | image-text-to-text | 25.81B | other | 656 | 9.1k | 2026-12-01 |
| [OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) | image-text-to-text | 56.82B | apache-2.0 | 569 | 9.6k | 2026-12-04 |
| [OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED) | image-text-to-text | 55.96B | apache-2.0 | 564 | 214.9k | 2026-12-04 |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | image-text-to-text | – | apache-2.0 | 544 | 2.9M | 2026-12-04 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 82 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | automatic-speech-recognition | 2.15B | apache-2.0 | 578 | 10.7k | 2026-12-04 |
| [higurashi-ai/Haru-122B-A10B-Preview](https://huggingface.co/higurashi-ai/Haru-122B-A10B-Preview) | audio-to-audio | 123.34B | apache-2.0 | 318 | 668 | 2026-11-25 |
| [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | automatic-speech-recognition | 0.46B | apache-2.0 | 292 | 8.9k | 2026-12-04 |
| [salesforce-sovereign-intelligence/SOV-Omni-1-Mini](https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini) | audio-text-to-text | 31.39B | apache-2.0 | 132 | 383 | 2026-11-30 |
| [Aratako/Irodori-TTS-v5-Small](https://huggingface.co/Aratako/Irodori-TTS-v5-Small) | text-to-speech | 1.19B | mit | 131 | 0 | 2026-12-07 |
| [FunAudioLLM/Qwen-Audio-3.1-Jev](https://huggingface.co/FunAudioLLM/Qwen-Audio-3.1-Jev) | audio-classification | 34.84B | cc-by-nc-sa-4.0 | 97 | 1.3k | 2026-11-30 |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | audio-to-audio | – | cc-by-4.0 | 81 | 1.7k | 2026-12-07 |
| [adventists-ai/Sophon-Realtime-v2-29B](https://huggingface.co/adventists-ai/Sophon-Realtime-v2-29B) | audio-to-audio | – | apache-2.0 | 70 | 201 | 2026-12-05 |
| [lion-ai/wilga](https://huggingface.co/lion-ai/wilga) | text-to-speech | – | cc-by-nc-4.0 | 42 | 596 | 2026-11-24 |
| [cloud0day3/spero-1](https://huggingface.co/cloud0day3/spero-1) | text-to-speech | – | apache-2.0 | 40 | 457 | 2026-12-03 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 129 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA](https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA) | image-text-to-text | – | apache-2.0 | 282 | 11.7k | 2026-12-04 |
| [DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-V2.0-200x-NEO-GGUF](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-V2.0-200x-NEO-GGUF) | image-text-to-text | – | apache-2.0 | 119 | 34.0k | 2026-12-04 |
| [DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-200x-INST-REASON-AI-AGI-NEO-GGUF](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-200x-INST-REASON-AI-AGI-NEO-GGUF) | image-text-to-text | – | apache-2.0 | 107 | 2.7k | 2026-12-04 |
| [LPFchan/Qwen3.8-Flash-Next-Multilingual-Fix-LoRA](https://huggingface.co/LPFchan/Qwen3.8-Flash-Next-Multilingual-Fix-LoRA) | image-text-to-text | – | apache-2.0 | 13 | 435 | 2026-12-05 |
| [AyAI2Team/AyAI_9B_v3](https://huggingface.co/AyAI2Team/AyAI_9B_v3) | text-generation | – | mit | 3 | 965 | 2026-12-01 |
| [pentacoxian-dev/Qwen4-35B-A3B-LangCohesive-v3.7-GGUF](https://huggingface.co/pentacoxian-dev/Qwen4-35B-A3B-LangCohesive-v3.7-GGUF) | gguf | – | apache-2.0 | 2 | 2.2k | 2026-12-07 |
| [Josyhf/Qwen4-35B-A3B-Multilingual-Fix-v2.0-GGUF](https://huggingface.co/Josyhf/Qwen4-35B-A3B-Multilingual-Fix-v2.0-GGUF) | image-text-to-text | – | apache-2.0 | 2 | 2.1k | 2026-12-06 |
| [mradermacher/MiRAI-2.5-GGUF](https://huggingface.co/mradermacher/MiRAI-2.5-GGUF) | gguf | – | apache-2.0 | 2 | 1.8k | 2026-12-06 |
| [ECS/Qwen4-35B-A3B-Multilingual-Enhanced](https://huggingface.co/ECS/Qwen4-35B-A3B-Multilingual-Enhanced) | image-text-to-text | – | apache-2.0 | 2 | 1.1k | 2026-12-06 |
| [K-Ai-Official/MiRAI-2.5](https://huggingface.co/K-Ai-Official/MiRAI-2.5) | text-generation | 7.25B | apache-2.0 | 2 | 485 | 2026-12-05 |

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
