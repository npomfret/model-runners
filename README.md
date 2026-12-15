# Local chat and coding on a Mac Studio

**Start with Qwen4 in llama.cpp for coding.** One server provides browser chat and an OpenAI-compatible endpoint for OpenCode. It can read Qwen4’s large embedding table from the external SSD on demand. For the simplest setup with native Mac chat, use [Ollama and Gemma 4](#ollama-and-gemma-4).

Research updated 15 December 2026. These are candidates to test on an M2 Max with 32 GB unified memory. Neither setup has been benchmarked on this Mac.

## Why the drive matters

The external APFS SSD at `/Volumes/CORSAIR2TB` had 1.7 TB free at the last check. The internal disk had 43 GiB free. Keep weights on the SSD and stop the server before ejecting it.

[Qwen4-35B-A3B](https://github.com/QwenLM/Qwen4) activates about 3 billion parameters per token. The other weights still need storage. [Ollama’s default Qwen4 download](https://ollama.com/library/qwen4/tags) is 36–37 GB. Moving that download to the SSD alone won’t reduce the memory needed for inference.

[Unsloth’s Qwen4 guide](https://unsloth.ai/docs/models/qwen4) recommends the four-bit `UD-Q4_K_XL` build for 32 GB Macs. Its separate embedding table, called the engram, can stay on disk. The trade-off is that SSD latency can affect generation. Unsloth Desktop automates this placement if you prefer a GUI.

## Qwen4 with llama.cpp

Install [Homebrew](https://brew.sh/) if needed. Use a recent [llama.cpp build with Qwen4 support](https://github.com/ggml-org/llama.cpp/pull/33626). Install OpenCode once for either setup.

```sh
brew install llama.cpp hf
npm install -g opencode-ai
```

Download both [GGUF parts](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/UD-Q4_K_XL) directly to the SSD. This setup is for text chat and code. The mount check prevents accidentally creating a model directory on the internal disk.

```sh
drive=/Volumes/CORSAIR2TB
mount | grep -Fq " on $drive (" &&
  HF_HOME="$drive/models/huggingface" hf download unsloth/Qwen4-35B-A3B-GGUF \
    --include 'UD-Q4_K_XL/*.gguf' --local-dir "$drive/models/qwen4"
```

Start the server in a terminal. Point it at the first part. It finds the second automatically. The memory mapping and lazy loading flags let it read the engram as needed.

```sh
llama-server \
  --model /Volumes/CORSAIR2TB/models/qwen4/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU \
  --alias qwen4 --host 127.0.0.1 --port 8080 \
  --ctx-size 65536 --parallel 1 --jinja \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
```

Open [local chat](http://127.0.0.1:8080) in a browser. Check [the model list](http://127.0.0.1:8080/v1/models) for `qwen4`. If the server rejects a flag, check `llama-server --help` and update llama.cpp. Keep the server running while you code.

### OpenCode

In a second terminal, change to the project you want to work on. This [OpenCode configuration](https://opencode.ai/docs/config/) applies to one invocation and leaves project files alone.

```sh
OPENCODE_CONFIG_CONTENT='{
  "provider": {
    "local": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Local llama.cpp",
      "options": { "baseURL": "http://127.0.0.1:8080/v1" },
      "models": {
        "qwen4": {
          "name": "Qwen4",
          "limit": { "context": 65536, "output": 8192 }
        }
      }
    }
  },
  "model": "local/qwen4",
  "small_model": "local/qwen4"
}' opencode
```

Check that OpenCode shows the local model. Start in Plan mode and ask it to read `package.json` and identify the test command. Watch the server terminal for requests. Local inference still allows tools such as web fetch to use the network.

## Ollama and Gemma 4

[Ollama for Mac](https://ollama.com/download/mac) includes chat. [Gemma 4 12B MLX](https://ollama.com/blog/mlx-performance) is a roughly 8 GB download that leaves more memory for your IDE, tests and conversation history.

1. Quit Ollama. Run the following in Terminal before reopening the app. [Ollama documents this macOS configuration](https://docs.ollama.com/faq). Repeat after logging back in if using `launchctl setenv`. Existing models stay in their original directory.

   ```sh
   drive=/Volumes/CORSAIR2TB
   mount | grep -Fq " on $drive (" &&
     mkdir -p "$drive/models/ollama" &&
     launchctl setenv OLLAMA_MODELS "$drive/models/ollama" &&
     open -a Ollama
   ```

2. In Ollama settings, set [context length](https://docs.ollama.com/context-length) to 64K for [OpenCode](https://docs.ollama.com/integrations/opencode). Pull the model and select it in the app for chat.

   ```sh
   ollama pull gemma4:12b-mlx
   du -sh /Volumes/CORSAIR2TB/models/ollama
   ```

3. From the project you want to edit, run the following.

   ```sh
   ollama launch opencode --model gemma4:12b-mlx
   ```

   Use `ollama ps` in another terminal to check the loaded model, GPU use and context length.

## How to choose

Run one model at a time with your usual IDE and browser open. Stop llama.cpp with Ctrl-C or unload Gemma with `ollama stop gemma4:12b-mlx`.

Give each model the same small TypeScript bug on the same clean revision. Ask for a failing regression test, a fix and a passing test run. Check the diff and test output yourself. Record time to first response, total time to a correct fix, failed tool calls and swap growth in Activity Monitor. Repeat with a warm model to separate loading time from everyday use.

Prefer the model that completes the task reliably while the Mac stays responsive. If Qwen4 creates sustained memory pressure, try Unsloth’s smaller `UD-IQ4_XS` build or use Gemma. A model’s advertised maximum context says little about how much context fits alongside your development tools.
