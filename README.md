# SmolLM2-135M WASM Demo

An experimental ~85MB language model running entirely in your browser.

## How It Works

- **Model**: [`SmolLM2-135M`](https://huggingface.co/HuggingFaceTB/SmolLM2-135M) distilled from `SmolLM2-1.7B-Instruct`, quantized to ~Q4
- **Runtime**: [wllama](https://github.com/nicepkg/wllama) (llama.cpp compiled to WebAssembly)
- **Size**: 85MB download, runs in-browser on any device

## Try It

Visit: https://lastbytellc.github.io/smollm2-135m-wasm-demo/

Or run locally:

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

## Architecture

Browser → wllama (WASM) → llama.cpp → SmolLM2-135M GGUF (85MB, cached)

No backend. The model downloads once from HuggingFace and is cached by the browser.

## License

Apache 2.0
