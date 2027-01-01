# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2027-01-01 · catalog size: Vision: 960 · Speech: 996 · LLM Indonesia: 1483 · [today's report](reports/2027/01/2027-01-01.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 74 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | image-text-to-text | 753.99B | other | 1.4k | 23.3k | 2026-12-01 |
| [inclusionAI/Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | image-text-to-text | 564.47B | mit | 674 | 7.6k | 2026-12-24 |
| [Agnes-AI/Agnes-3.1-Flash](https://huggingface.co/Agnes-AI/Agnes-3.1-Flash) | image-text-to-text | 63.62B | apache-2.0 | 225 | 0 | 2026-12-31 |
| [ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF) | image-text-to-text | – | other | 224 | 592.2k | 2026-12-26 |
| [zai-org/GLM-5.4-BF16](https://huggingface.co/zai-org/GLM-5.4-BF16) | image-text-to-text | 753.99B | other | 223 | 24.6k | 2026-12-01 |
| [inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1](https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1) | image-text-to-text | 0.87B | apache-2.0 | 206 | 57.3k | 2026-12-24 |
| [Ash-Eriga/Inkling-2-Mini-Thinkingless](https://huggingface.co/Ash-Eriga/Inkling-2-Mini-Thinkingless) | image-text-to-text | 26.39B | apache-2.0 | 178 | 621 | 2026-12-26 |
| [Agnes-AI/Agnes-3.1-Pro](https://huggingface.co/Agnes-AI/Agnes-3.1-Pro) | image-text-to-text | 198.13B | other | 130 | 0 | 2026-12-31 |
| [inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1](https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1) | image-text-to-text | 56.82B | apache-2.0 | 81 | 41.7k | 2026-12-27 |
| [Ash-Eriga/Inkling-2-Mini-Thinkingless-GGUF](https://huggingface.co/Ash-Eriga/Inkling-2-Mini-Thinkingless-GGUF) | image-text-to-text | – | apache-2.0 | 52 | 56.6k | 2026-12-26 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 108 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [facebook/stem-fission](https://huggingface.co/facebook/stem-fission) | audio-to-audio | – | mit | 393 | 0 | 2026-12-24 |
| [inclusionAI/LLaDA3.0-Live](https://huggingface.co/inclusionAI/LLaDA3.0-Live) | text-to-speech | – | – | 214 | 1.1k | 2026-12-28 |
| [Aratako/Drama-3-Japanese-v2](https://huggingface.co/Aratako/Drama-3-Japanese-v2) | text-to-speech | 35.9B | other | 181 | 1.2k | 2026-12-27 |
| [inclusionAI/GroovaMusic](https://huggingface.co/inclusionAI/GroovaMusic) | text-to-audio | – | other | 102 | 23 | 2026-12-17 |
| [BananaPeelLabs/peel-listen-1](https://huggingface.co/BananaPeelLabs/peel-listen-1) | automatic-speech-recognition | – | apache-2.0 | 61 | 570 | 2026-12-28 |
| [kevinzhow/mili-tts](https://huggingface.co/kevinzhow/mili-tts) | text-to-speech | – | apache-2.0 | 53 | 7.1k | 2026-12-28 |
| [mahimairaja/tinyasr.blood](https://huggingface.co/mahimairaja/tinyasr.blood) | automatic-speech-recognition | 0.06B | apache-2.0 | 29 | 6 | 2026-12-30 |
| [devpatel19/atlas-tts](https://huggingface.co/devpatel19/atlas-tts) | text-to-speech | – | apache-2.0 | 29 | 0 | 2026-12-30 |
| [amx-community/TinyASR-GGUF](https://huggingface.co/amx-community/TinyASR-GGUF) | automatic-speech-recognition | – | gpl-3.0 | 27 | 19.9k | 2026-12-24 |
| [kuln4/berrah](https://huggingface.co/kuln4/berrah) | text-to-speech | 2.29B | apache-2.0 | 23 | 0 | 2026-12-31 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 113 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored](https://huggingface.co/spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored) | image-text-to-text | – | other | 9 | 303 | 2026-12-21 |
| [spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored-GGUF](https://huggingface.co/spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored-GGUF) | image-text-to-text | – | other | 4 | 20.4k | 2026-12-28 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACSI](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACSI) | image-text-to-text | – | other | 4 | 150 | 2026-12-21 |
| [SomeSong/genix-1-looped](https://huggingface.co/SomeSong/genix-1-looped) | – | 0.49B | mit | 3 | 110 | 2026-12-30 |
| [nexus-syntegra/LFM3-1.7B-DoomQuant-GGUF](https://huggingface.co/nexus-syntegra/LFM3-1.7B-DoomQuant-GGUF) | text-generation | – | other | 3 | 107 | 2026-12-30 |
| [Pret6/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF](https://huggingface.co/Pret6/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF) | image-text-to-text | – | apache-2.0 | 2 | 4.8k | 2026-12-28 |
| [cremefriache/ravenvault-kestrel-gguf](https://huggingface.co/cremefriache/ravenvault-kestrel-gguf) | gguf | – | mit | 2 | 2.1k | 2026-12-29 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACSI-Basalt](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACSI-Basalt) | image-text-to-text | – | other | 2 | 1.5k | 2026-12-26 |
| [optimainetwork/OptimAI-Text-Edge-GGUF](https://huggingface.co/optimainetwork/OptimAI-Text-Edge-GGUF) | text-generation | – | apache-2.0 | 2 | 175 | 2026-12-29 |
| [kantesti/insight-covid-flu-31b](https://huggingface.co/kantesti/insight-covid-flu-31b) | text-generation | 31.27B | apache-2.0 | 2 | 157 | 2026-12-28 |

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
