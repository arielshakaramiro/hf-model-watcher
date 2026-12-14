# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-12-14 · catalog size: Vision: 750 · Speech: 747 · LLM Indonesia: 1137 · [today's report](reports/2026/12/2026-12-14.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 87 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | image-text-to-text | – | apache-2.0 | 2.1k | 4.5M | 2026-12-05 |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | image-text-to-text | 763.21B | mit | 1.4k | 0 | 2026-12-12 |
| [nokeepai/Qwen4-35B-A3B-Unbound-GGUF](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF) | image-text-to-text | – | apache-2.0 | 521 | 1.3M | 2026-12-05 |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | image-text-to-text | – | apache-2.0 | 490 | 1.1M | 2026-12-07 |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | image-text-to-text | 56.82B | apache-2.0 | 459 | 3.3k | 2026-12-07 |
| [huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF) | image-text-to-text | – | apache-2.0 | 371 | 1.4M | 2026-12-09 |
| [SyzygyResearch/Majorana-1](https://huggingface.co/SyzygyResearch/Majorana-1) | image-text-to-text | – | apache-2.0 | 362 | 2.7k | 2026-12-07 |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | image-text-to-text | 26.39B | apache-2.0 | 332 | 4.6k | 2026-12-09 |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | image-text-to-text | 56.82B | apache-2.0 | 281 | 1.5k | 2026-12-08 |
| [davidondrej/Qwen4-35B-A3B-Cloudroom-GGUF](https://huggingface.co/davidondrej/Qwen4-35B-A3B-Cloudroom-GGUF) | image-text-to-text | – | apache-2.0 | 225 | 202.4k | 2026-12-07 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 125 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | automatic-speech-recognition | 2.15B | apache-2.0 | 996 | 29.9k | 2026-12-04 |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | text-to-audio | – | other | 672 | 5.4k | 2026-12-11 |
| [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | automatic-speech-recognition | 0.46B | apache-2.0 | 542 | 22.6k | 2026-12-04 |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | audio-to-audio | – | cc-by-4.0 | 480 | 18.0k | 2026-12-07 |
| [Aratako/Irodori-TTS-v5-Small](https://huggingface.co/Aratako/Irodori-TTS-v5-Small) | text-to-speech | 1.19B | mit | 285 | 0 | 2026-12-07 |
| [adventists-ai/Sophon-Realtime-v2-29B](https://huggingface.co/adventists-ai/Sophon-Realtime-v2-29B) | audio-to-audio | – | apache-2.0 | 227 | 847 | 2026-12-05 |
| [voxnexusai/VoxNexus-ASR-en-24M-v1](https://huggingface.co/voxnexusai/VoxNexus-ASR-en-24M-v1) | automatic-speech-recognition | – | other | 123 | 136 | 2026-11-27 |
| [Comfy-Org/ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash) | text-to-audio | – | other | 71 | 36.9k | 2026-12-10 |
| [herimor/voxtream3](https://huggingface.co/herimor/voxtream3) | text-to-speech | 0.47B | cc-by-nc-4.0 | 60 | 19.0k | 2026-12-06 |
| [mrfakename/overtone](https://huggingface.co/mrfakename/overtone) | audio-to-audio | – | apache-2.0 | 49 | 0 | 2026-12-12 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 143 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-V2.0-200x-NEO-GGUF](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-V2.0-200x-NEO-GGUF) | image-text-to-text | – | apache-2.0 | 130 | 91.5k | 2026-12-04 |
| [DavidAU/Qwen4-35B-A3B-Heavy-Deckard-Turbo-Brilliance-2.0-200x-GGUF](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Heavy-Deckard-Turbo-Brilliance-2.0-200x-GGUF) | image-text-to-text | – | apache-2.0 | 30 | 13.9k | 2026-12-09 |
| [DavidAU/Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x) | image-text-to-text | 56.82B | apache-2.0 | 24 | 805 | 2026-12-11 |
| [mradermacher/Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x-GGUF](https://huggingface.co/mradermacher/Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x-GGUF) | gguf | – | apache-2.0 | 7 | 47.4k | 2026-12-11 |
| [mradermacher/VesperaRP-V1-12B-GGUF](https://huggingface.co/mradermacher/VesperaRP-V1-12B-GGUF) | gguf | – | apache-2.0 | 4 | 2.7k | 2026-12-09 |
| [RheinIndustries/Qwen4-35B-A3B-LangLock-LoRA](https://huggingface.co/RheinIndustries/Qwen4-35B-A3B-LangLock-LoRA) | text-generation | – | apache-2.0 | 4 | 2.2k | 2026-12-07 |
| [aitf-komdigi/KomdigiPNP-PJOclassification-4B-SFT](https://huggingface.co/aitf-komdigi/KomdigiPNP-PJOclassification-4B-SFT) | text-generation | 4.02B | – | 4 | 13 | 2026-12-14 |
| [Wolkyen/Minico-M2-1.7B-GGUF](https://huggingface.co/Wolkyen/Minico-M2-1.7B-GGUF) | text-generation | – | other | 2 | 2.4k | 2026-12-13 |
| [ridloabelian/nusaagent-qwen3-4b-gguf](https://huggingface.co/ridloabelian/nusaagent-qwen3-4b-gguf) | text-generation | – | apache-2.0 | 2 | 771 | 2026-12-09 |
| [mradermacher/Kosei-4-4B-GGUF](https://huggingface.co/mradermacher/Kosei-4-4B-GGUF) | gguf | – | apache-2.0 | 1 | 1.7k | 2026-12-13 |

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
