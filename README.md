# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-12-12 · catalog size: Vision: 727 · Speech: 720 · LLM Indonesia: 1098 · [today's report](reports/2026/12/2026-12-12.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 83 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | image-text-to-text | – | apache-2.0 | 1.9k | 3.6M | 2026-12-05 |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | image-text-to-text | – | apache-2.0 | 429 | 681.9k | 2026-12-07 |
| [nokeepai/Qwen4-35B-A3B-Unbound-GGUF](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF) | image-text-to-text | – | apache-2.0 | 427 | 835.8k | 2026-12-05 |
| [SyzygyResearch/Majorana-1](https://huggingface.co/SyzygyResearch/Majorana-1) | image-text-to-text | – | apache-2.0 | 333 | 2.4k | 2026-12-07 |
| [huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF) | image-text-to-text | – | apache-2.0 | 252 | 339.8k | 2026-12-09 |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | image-text-to-text | 56.82B | apache-2.0 | 250 | 829 | 2026-12-07 |
| [DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-V2.0-200x-NEO-GGUF](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-V2.0-200x-NEO-GGUF) | image-text-to-text | – | apache-2.0 | 203 | 196.0k | 2026-12-04 |
| [oracomputing/Qwen4-35B-A3B-Ora-GGUF](https://huggingface.co/oracomputing/Qwen4-35B-A3B-Ora-GGUF) | image-text-to-text | – | apache-2.0 | 177 | 40.2k | 2026-12-09 |
| [AtomicChat/Qwen4-35B-A3B-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-GGUF) | image-text-to-text | – | apache-2.0 | 170 | 618.3k | 2026-12-04 |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | image-text-to-text | 26.39B | apache-2.0 | 169 | 828 | 2026-12-09 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 113 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | automatic-speech-recognition | 2.15B | apache-2.0 | 897 | 23.5k | 2026-12-04 |
| [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | automatic-speech-recognition | 0.46B | apache-2.0 | 475 | 18.0k | 2026-12-04 |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | audio-to-audio | – | cc-by-4.0 | 391 | 13.0k | 2026-12-07 |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | text-to-audio | – | other | 355 | 1.3k | 2026-12-11 |
| [Aratako/Irodori-TTS-v5-Small](https://huggingface.co/Aratako/Irodori-TTS-v5-Small) | text-to-speech | 1.19B | mit | 246 | 0 | 2026-12-07 |
| [adventists-ai/Sophon-Realtime-v2-29B](https://huggingface.co/adventists-ai/Sophon-Realtime-v2-29B) | audio-to-audio | – | apache-2.0 | 193 | 672 | 2026-12-05 |
| [FunAudioLLM/Qwen-Audio-3.1-Jev](https://huggingface.co/FunAudioLLM/Qwen-Audio-3.1-Jev) | audio-classification | 34.84B | cc-by-nc-sa-4.0 | 127 | 1.6k | 2026-11-30 |
| [voxnexusai/VoxNexus-ASR-en-24M-v1](https://huggingface.co/voxnexusai/VoxNexus-ASR-en-24M-v1) | automatic-speech-recognition | – | other | 122 | 112 | 2026-11-27 |
| [herimor/voxtream3](https://huggingface.co/herimor/voxtream3) | text-to-speech | 0.47B | cc-by-nc-4.0 | 50 | 11.7k | 2026-12-06 |
| [Comfy-Org/ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash) | text-to-audio | – | other | 50 | 4.8k | 2026-12-10 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 145 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-V2.0-200x-NEO-GGUF](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-V2.0-200x-NEO-GGUF) | image-text-to-text | – | apache-2.0 | 130 | 91.5k | 2026-12-04 |
| [DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-200x-INST-REASON-AI-AGI-NEO-GGUF](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-200x-INST-REASON-AI-AGI-NEO-GGUF) | image-text-to-text | – | apache-2.0 | 107 | 2.7k | 2026-12-04 |
| [DavidAU/Qwen4-35B-A3B-Heavy-Deckard-Turbo-Brilliance-2.0-200x-GGUF](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Heavy-Deckard-Turbo-Brilliance-2.0-200x-GGUF) | image-text-to-text | – | apache-2.0 | 29 | 6.5k | 2026-12-09 |
| [LPFchan/Qwen3.8-Flash-Next-Multilingual-Fix-LoRA](https://huggingface.co/LPFchan/Qwen3.8-Flash-Next-Multilingual-Fix-LoRA) | image-text-to-text | – | apache-2.0 | 15 | 591 | 2026-12-05 |
| [DavidAU/Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x) | image-text-to-text | 56.82B | apache-2.0 | 14 | 325 | 2026-12-11 |
| [mradermacher/VesperaRP-V1-12B-GGUF](https://huggingface.co/mradermacher/VesperaRP-V1-12B-GGUF) | gguf | – | apache-2.0 | 3 | 2.5k | 2026-12-09 |
| [RheinIndustries/Qwen4-35B-A3B-LangLock-LoRA](https://huggingface.co/RheinIndustries/Qwen4-35B-A3B-LangLock-LoRA) | text-generation | – | apache-2.0 | 3 | 1.4k | 2026-12-07 |
| [mradermacher/Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x-GGUF](https://huggingface.co/mradermacher/Qwen4-35B-A3B-Heavy-Deckard-UNCENSORED-Turbo-Brilliance-2.0-200x-GGUF) | gguf | – | apache-2.0 | 2 | 31.5k | 2026-12-11 |
| [Josyhf/Qwen4-35B-A3B-Multilingual-Fix-v2.0-GGUF](https://huggingface.co/Josyhf/Qwen4-35B-A3B-Multilingual-Fix-v2.0-GGUF) | image-text-to-text | – | apache-2.0 | 2 | 3.3k | 2026-12-06 |
| [pentacoxian-dev/Qwen4-35B-A3B-LangCohesive-v3.7-GGUF](https://huggingface.co/pentacoxian-dev/Qwen4-35B-A3B-LangCohesive-v3.7-GGUF) | gguf | – | apache-2.0 | 2 | 2.5k | 2026-12-07 |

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
