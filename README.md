# QWETHOS-Uncensored

Run your own uncensored coding AI model on a free Kaggle or Colab GPU and use it like an API.

QWETHOS is one Jupyter notebook. By default it loads a community uncensored version of Qwen 27B (Q4_K_M), and it keeps a smaller 9B model (Qwythos) on disk as a backup. You click **Run All**, it sets everything up, and you get an OpenAI-style API (`/v1/chat/completions`) that works with tools like OpenCode, Cursor, Cline, Continue and Open WebUI.

## What it does

- Starts a local model server (GGUF models, built on llama.cpp) on a T4 GPU
- Gives you an API with a key, so any OpenAI-compatible tool can connect
- Adds tools for the model: web search, page fetch, code search, repo reading
- Supports MCP servers and a set of ready-made skills
- Has a web console to chat, watch tasks and manage skills
- Can run long tasks in the background and be controlled from Telegram (optional)
- Can create a temporary public HTTPS link so you can use it from your own laptop

## Quick start (Kaggle)

1. Open Kaggle, click **Create > New Notebook > File > Import Notebook** and upload `QWETHOS_COLAB_KAGGLE.ipynb`.
2. In the session settings, turn on **GPU T4 x2** and **Internet**. Set **Persistence** to **Files only**.
3. Click **Run All** in the editor. Do not use "Save & Run All", because that runs without a GPU.
4. Wait for `QWETHOS ONLINE: HEALTHY`. The notebook then prints your API address and model name.
5. In your tool, set the base URL to the printed `https://...trycloudflare.com/v1`, use your API key, and choose the model `qwythos-auto`.

The first run takes about 30 to 45 minutes because it installs and downloads everything. Later runs with saved files are much faster.

## Models

| Model | Role |
| --- | --- |
| Qwen3.8 27B Uncensored (Q4_K_M) | Main model. About 18 GB download |
| Qwythos 9B v2 (Q6_K) | Backup model, already tested live on Kaggle |

The uncensored model is a community build and not the official one. It has fewer safety limits, so you are responsible for how you use it. Set `QW_ENABLE_27B=0` to skip the 27B download and use only the 9B.

## Files in this repo

| File | What it is |
| --- | --- |
| `QWETHOS_COLAB_KAGGLE.ipynb` | The main notebook. It contains the whole backend inside it |
| `qwen3_coder_30b_kaggle_ollama.ipynb` | A smaller notebook to run Qwen3 Coder 30B with Ollama on Kaggle |

## Settings

You can change behaviour with Kaggle or Colab **Secrets**, without editing code. Some useful ones:

| Secret | What it does |
| --- | --- |
| `QWYTHOS_API_KEY` | Your own API key. If you do not set one, a strong key is created for you |
| `QW_QUICK_TUNNEL=1` | Creates a temporary public HTTPS link |
| `QW_ENABLE_27B=0` | Skips the large 27B model download |
| `QW_ENABLE_BROWSER=1` | Turns on browser automation |
| `QW_TELEGRAM_ENABLE=1` | Turns on Telegram control (needs bot token and allowed user IDs) |

Never share your API key and your tunnel link together in public.

## Current status

- The core backend was tested live on Kaggle with two T4 GPUs: server start, a real model reply, a real tool call, and MCP tools.
- Colab, the 27B model, browser automation and Telegram are built but not fully tested live yet.
- Kaggle sessions stop after about 12 hours, so this is not a 24x7 server.
- Local models are not the same level as the biggest paid models. Check the results yourself.

## Notes

- Some model files are community models. Check the licence of each model before you use it.
- Use it only for work you are allowed to do. Follow the law and the rules of the platform you run it on (Kaggle and Colab have their own terms).

## Author

Rahul Yadav (SWEHUL), Python and automation developer from Bengaluru.
