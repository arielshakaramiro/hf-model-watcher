# HF Model Watcher

A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:

- **Vision**: image classification, detection, segmentation, depth, vision-language models
- **Speech**: speech recognition, text-to-speech, audio models
- **LLM Indonesia**: every new language model tagged with Indonesian (`id`)

Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog, writes a short daily report, and refreshes the section below.

## Recent additions

<!-- WATCHER_START -->
_Last updated 2026-12-30 · catalog size: Vision: 934 · Speech: 956 · LLM Indonesia: 1444 · [today's report](reports/2026/12/2026-12-30.md)_

### Vision

New computer-vision and vision-language models that are already getting attention.

Most-liked of the 72 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | image-text-to-text | 220.26B | other | 699 | 9.4k | 2026-12-22 |
| [inclusionAI/Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | image-text-to-text | 564.47B | mit | 603 | 5.3k | 2026-12-24 |
| [ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | image-text-to-text | – | other | 441 | 882.8k | 2026-12-24 |
| [inclusionAI/Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) | image-text-to-text | 56.82B | apache-2.0 | 348 | 7.8k | 2026-12-22 |
| [Eas00000n/RepressedMouse](https://huggingface.co/Eas00000n/RepressedMouse) | image-text-to-text | 11.96B | apache-2.0 | 338 | 260.6k | 2026-12-23 |
| [inclusionAI/Agent-Venus-125BA6B](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B) | image-text-to-text | 180B | other | 256 | 5.0k | 2026-12-22 |
| [davidondrej/DeepSeek-V4.1-Flash-1214-Cloudroom-GGUF](https://huggingface.co/davidondrej/DeepSeek-V4.1-Flash-1214-Cloudroom-GGUF) | image-text-to-text | – | mit | 242 | 303.3k | 2026-12-21 |
| [ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF) | image-text-to-text | – | other | 180 | 250.1k | 2026-12-26 |
| [inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1](https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1) | image-text-to-text | 0.87B | apache-2.0 | 169 | 29.3k | 2026-12-24 |
| [Ash-Eriga/Inkling-2-Mini-Thinkingless](https://huggingface.co/Ash-Eriga/Inkling-2-Mini-Thinkingless) | image-text-to-text | 26.39B | apache-2.0 | 146 | 420 | 2026-12-26 |

[Full catalog →](catalog/vision.csv)

### Speech

New speech recognition, text-to-speech and audio models that are already getting attention.

Most-liked of the 82 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [facebook/stem-fission](https://huggingface.co/facebook/stem-fission) | audio-to-audio | – | mit | 200 | 0 | 2026-12-24 |
| [Aratako/Drama-3-Japanese-v2](https://huggingface.co/Aratako/Drama-3-Japanese-v2) | text-to-speech | 35.9B | other | 145 | 966 | 2026-12-27 |
| [inclusionAI/LLaDA3.0-Live](https://huggingface.co/inclusionAI/LLaDA3.0-Live) | text-to-speech | – | – | 140 | 0 | 2026-12-28 |
| [BananaPeelLabs/peel-listen-1](https://huggingface.co/BananaPeelLabs/peel-listen-1) | automatic-speech-recognition | – | apache-2.0 | 53 | 328 | 2026-12-28 |
| [SakanaAI/longtail-tts](https://huggingface.co/SakanaAI/longtail-tts) | text-to-speech | 1.92B | other | 44 | 585 | 2026-12-23 |
| [kevinzhow/mili-tts](https://huggingface.co/kevinzhow/mili-tts) | text-to-speech | – | apache-2.0 | 30 | 298 | 2026-12-28 |
| [jasperketon3/stem-fission-mlx](https://huggingface.co/jasperketon3/stem-fission-mlx) | audio-to-audio | – | mit | 16 | 0 | 2026-12-29 |
| [anandh8x/ATD-Nano](https://huggingface.co/anandh8x/ATD-Nano) | voice-activity-detection | – | apache-2.0 | 16 | 0 | 2026-12-27 |
| [uezo/maid-k2-3481-chibi-tts](https://huggingface.co/uezo/maid-k2-3481-chibi-tts) | text-to-speech | 0B | apache-2.0 | 15 | 471 | 2026-12-28 |
| [FeanorLabs/Kirinki-Global](https://huggingface.co/FeanorLabs/Kirinki-Global) | automatic-speech-recognition | 0.44B | apache-2.0 | 15 | 167 | 2026-12-23 |

[Full catalog →](catalog/speech.csv)

### LLM Indonesia

Every new language model tagged with Indonesian (`id`), including base, instruct, GGUF and LoRA releases.

Most-liked of the 104 added in the last 7 days:

| Model | Task | Size | License | ❤️ | ⬇️ | Created |
|-------|------|-----:|---------|---:|---:|---------|
| [mradermacher/Total-Recall-8B-GGUF](https://huggingface.co/mradermacher/Total-Recall-8B-GGUF) | gguf | – | other | 12 | 3.9k | 2026-12-23 |
| [spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored](https://huggingface.co/spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored) | image-text-to-text | – | other | 9 | 303 | 2026-12-21 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACSI](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACSI) | image-text-to-text | – | other | 4 | 150 | 2026-12-21 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACI](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACI) | image-text-to-text | – | other | 4 | 60 | 2026-12-21 |
| [spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored-GGUF](https://huggingface.co/spellbreak/NemoChonk-Nano-95B-A7B-Preview-uncensored-GGUF) | image-text-to-text | – | other | 2 | 1.6k | 2026-12-28 |
| [omegalyss/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF](https://huggingface.co/omegalyss/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF) | image-text-to-text | – | apache-2.0 | 1 | 3.9k | 2026-12-25 |
| [Pret6/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF](https://huggingface.co/Pret6/Qwen3.5-9B-The-Defiant-Fable-Uncensored-Heretic-NEO-IMATRIX-MAX-MTP-GGUF) | image-text-to-text | – | apache-2.0 | 1 | 3.2k | 2026-12-28 |
| [AikoKiss/NemoChonk-Nano-95B-A7B-ACSI-Basalt](https://huggingface.co/AikoKiss/NemoChonk-Nano-95B-A7B-ACSI-Basalt) | image-text-to-text | – | other | 1 | 1.3k | 2026-12-26 |
| [luapy/Sailor2-1B-Chat-Q4_K_M-GGUF](https://huggingface.co/luapy/Sailor2-1B-Chat-Q4_K_M-GGUF) | text-generation | – | apache-2.0 | 1 | 501 | 2026-12-24 |
| [Youssofal/Mistral-5-Nano-MTPLX-Optimized-Speed](https://huggingface.co/Youssofal/Mistral-5-Nano-MTPLX-Optimized-Speed) | image-text-to-text | 53.41B | other | 1 | 386 | 2026-12-26 |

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
