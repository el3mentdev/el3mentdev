<img src="./header.svg" width="100%" alt="Aiden Clark · @el3mentdev">

I lead engineering teams building AI into existing products, from healthcare workflows to software that turns policy documents into rules you can test.

At home I work on **local inference**. I care about how long a coding agent takes to pick up where it left off, how soon a voice starts speaking, and what I can fit on one GPU.

## How fast can one 4090 run Qwen?

[**Qwen Fast**](https://github.com/el3mentdev/qwen-fast) averaged **318.95 tokens/s** decoding Qwen4-35B-A3B on a single RTX 4090. I kept the experts on the GPU, put the 11.52 GB Engram table in system RAM and used DFlash2 for speculative decoding.

That’s four runs of 12 short coding prompts, one request at a time. I published the [raw timings](https://github.com/el3mentdev/qwen-fast/blob/main/results/qwen4.tsv), [reproduction steps](https://github.com/el3mentdev/qwen-fast#verify-the-result) and [benchmark harness](https://github.com/el3mentdev/local-llm-autoresearch) so you can try it on your own hardware.

## Faster responses on Apple Silicon

- [**DFlash MLX**](https://github.com/el3mentdev/dflash-mlx-autoresearch) · For a 27,000-token coding agent prompt, caching the repeated prefix cut warm prefill from about **85 seconds to 1.5 seconds** on an M5 Max, with identical output.
- [**Breeze TTS**](https://github.com/el3mentdev/breeze-tts-mlx-fast) · Caching the speech decoder’s work and batching guidance brought the first audio for directed speech down from **700 ms to 300 ms** on the same chip.

## Tools I wanted for myself

[**Lit Graph**](https://github.com/el3mentdev/lit-graph) · Follow a claim back through its citations to the equations and passages in the original papers. Explore the graph in a browser, from the terminal or through MCP.

[**PortBar**](https://github.com/el3mentdev/portbar) · Find the project behind `localhost:3000` by looking at a gallery of running apps in the Mac menu bar.

[**LLMBar**](https://github.com/el3mentdev/llmbar) · Start a model server, check its memory use and copy the endpoint when it’s ready.

[**PadMouse**](https://github.com/el3mentdev/padmouse) · I plugged a Mac into the TV and turned a PS4 controller into a trackpad. Hold Square to dictate a search from the couch.
