# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-12-31 · catalog size: Vision: 945 · Speech: 983 · LLM Indonesia: 1472 · [today's report](reports/2026/12/2026-12-31.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 71 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | image-text-to-text | 753.99B | other | 1.4k | 23.3k | 2026-12-01 |
| [inclusionAI/Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | image-text-to-text | 564.47B | mit | 653 | 6.4k | 2026-12-24 |
| [ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | image-text-to-text | – | other | 505 | 1.1M | 2026-12-24 |
| [davidondrej/DeepSeek-V4.1-Flash-1214-Cloudroom-GGUF](https://huggingface.co/davidondrej/DeepSeek-V4.1-Flash-1214-Cloudroom-GGUF) | image-text-to-text | – | mit | 281 | 346.8k | 2026-12-21 |
| [zai-org/GLM-5.4-BF16](https://huggingface.co/zai-org/GLM-5.4-BF16) | image-text-to-text | 753.99B | other | 223 | 24.6k | 2026-12-01 |
| [ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF) | image-text-to-text | – | other | 219 | 431.5k | 2026-12-26 |
| [inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1](https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1) | image-text-to-text | 0.87B | apache-2.0 | 202 | 43.8k | 2026-12-24 |
| [Ash-Eriga/Inkling-2-Mini-Thinkingless](https://huggingface.co/Ash-Eriga/Inkling-2-Mini-Thinkingless) | image-text-to-text | 26.39B | apache-2.0 | 177 | 519 | 2026-12-26 |
| [TaichuAI/ZDTaichu5.1-4B](https://huggingface.co/TaichuAI/ZDTaichu5.1-4B) | image-text-to-text | 5.65B | – | 118 | 4.9k | 2026-12-18 |
| [HauhauCS/Muse-Glimmer-1.5-30B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Muse-Glimmer-1.5-30B-Uncensored-HauhauCS-Aggressive) | image-text-to-text | – | other | 109 | 178.4k | 2026-12-22 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 99 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [facebook/stem-fission](https://huggingface.co/facebook/stem-fission) | audio-to-audio | – | mit | 321 | 0 | 2026-12-24 |
| [inclusionAI/LLaDA3.0-Live](https://huggingface.co/inclusionAI/LLaDA3.0-Live) | text-to-speech | – | – | 200 | 477 | 2026-12-28 |
| [Aratako/Drama-3-Japanese-v2](https://huggingface.co/Aratako/Drama-3-Japanese-v2) | text-to-speech | 35.9B | other | 177 | 1.1k | 2026-12-27 |
| [BananaPeelLabs/peel-listen-1](https://huggingface.co/BananaPeelLabs/peel-listen-1) | automatic-speech-recognition | – | apache-2.0 | 58 | 476 | 2026-12-28 |
| [inclusionAI/GroovaMusic](https://huggingface.co/inclusionAI/GroovaMusic) | text-to-audio | – | other | 41 | 0 | 2026-12-17 |
| [kevinzhow/mili-tts](https://huggingface.co/kevinzhow/mili-tts) | text-to-speech | – | apache-2.0 | 40 | 2.1k | 2026-12-28 |
| [amx-community/TinyASR-GGUF](https://huggingface.co/amx-community/TinyASR-GGUF) | automatic-speech-recognition | – | gpl-3.0 | 23 | 12.3k | 2026-12-24 |
| [FeanorLabs/Kirinki-Global](https://huggingface.co/FeanorLabs/Kirinki-Global) | automatic-speech-recognition | 0.44B | apache-2.0 | 20 | 301 | 2026-12-23 |
| [jasperketon3/stem-fission-mlx](https://huggingface.co/jasperketon3/stem-fission-mlx) | audio-to-audio | – | mit | 18 | 0 | 2026-12-29 |
| [uezo/maid-k2-3481-chibi-tts](https://huggingface.co/uezo/maid-k2-3481-chibi-tts) | text-to-speech | 0B | apache-2.0 | 17 | 987 | 2026-12-28 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 117 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored](https://huggingface.co/spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored) | image-text-to-text | – | other | 9 | 303 | 2026-12-21 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACSI](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACSI) | image-text-to-text | – | other | 4 | 150 | 2026-12-21 |
| [spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored-GGUF](https://huggingface.co/spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored-GGUF) | image-text-to-text | – | other | 3 | 16.8k | 2026-12-28 |
| [nexus-syntegra/LFM3-1.7B-DoomQuant-GGUF](https://huggingface.co/nexus-syntegra/LFM3-1.7B-DoomQuant-GGUF) | text-generation | – | other | 3 | 0 | 2026-12-30 |
| [Pret6/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF](https://huggingface.co/Pret6/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF) | image-text-to-text | – | apache-2.0 | 2 | 3.3k | 2026-12-28 |
| [cremefriache/ravenvault-kestrel-gguf](https://huggingface.co/cremefriache/ravenvault-kestrel-gguf) | gguf | – | mit | 2 | 247 | 2026-12-29 |
| [optimainetwork/OptimAI-Text-Edge-GGUF](https://huggingface.co/optimainetwork/OptimAI-Text-Edge-GGUF) | text-generation | – | apache-2.0 | 2 | 153 | 2026-12-29 |
| [kantesti/insight-covid-flu-31b](https://huggingface.co/kantesti/insight-covid-flu-31b) | text-generation | 31.27B | apache-2.0 | 2 | 150 | 2026-12-28 |
| [onekhe/onekhe1.0](https://huggingface.co/onekhe/onekhe1.0) | image-text-to-text | 4.66B | apache-2.0 | 2 | 85 | 2026-12-27 |
| [spellbreak/NemoChonk-Flash-422B-A24B-uncensored](https://huggingface.co/spellbreak/NemoChonk-Flash-422B-A24B-uncensored) | image-text-to-text | – | other | 2 | 60 | 2026-12-25 |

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
