### Dhiranjit Daimary

AI Intern at **Zydus Hospitals** · Integrated M.Sc. in Computational Statistics at **VIT Vellore**.  
I build ML and LLM systems from first principles—from pre-training small language models in PyTorch to full-stack agent architectures, backend APIs, and production healthcare AI.

**Featured Projects**
- [`llm-forge`](https://github.com/Dhiranjit/llm-forge) ([Weights](https://huggingface.co/Dhiran007/forge-360m)) — From-scratch PyTorch pre-training & SFT pipeline (Rust BPE tokenizer, resumable weighted-sampling `np.memmap` dataloader, `bfloat16` + `torch.compile`). Pre-trained **Forge-360M** (RoPE, RMSNorm, 4:1 GQA + QK-Norm, SwiGLU) on 10B tokens, ran packed ChatML SFT, and built an 8-tool chat + eval suite (51.43% zero-shot base avg, 61.8% tool-calling pass).
- [`orion-pax`](https://github.com/Dhiranjit/orion-pax) — JARVIS-style desktop AI assistant pairing full-duplex Gemini Live (low-latency voice reflexes) with an async reasoning LLM (`FastAPI WebSockets`) for multi-step tool calling, resumable/steerable tasks, shared Markdown memory + compaction, policy-gated Linux & Playwright MCP tools, and a Tauri/React/Three.js HUD.
- [`arxiv-paper-discovery`](https://github.com/Dhiranjit/arxiv-paper-discovery) — Fine-tuned SciBERT for 25-class multi-label classification across 2.3M+ arXiv papers (0.777 Macro F1, +7pp via class-imbalance weighting and PR-curve threshold tuning), served via FastAPI + Ray Serve with an interactive dashboard.

**Other Builds**
- [`voice-forge`](https://github.com/Dhiranjit/voice-forge) — Full-cast EPUB-to-audio-theater pipeline using a Gemini Director screenplay pass, persistent Cast Bible, local zero-shot Qwen3-TTS with emotion-clip switching, DSP audio mixing, and a synced browser reader.
- [`steep`](https://github.com/Dhiranjit/steep) — Local-first YouTube & lecture notes app (`FastAPI` + `SQLite`) extracting timestamped `yt-dlp` transcripts with streaming structured LLM summaries and clickable timestamps.
- [`rl-forge`](https://github.com/Dhiranjit/rl-forge) *(rebuilding)* — Reinforcement learning from scratch on Connect Four (MDPs and policy/value methods); initial prototype done, queued for a clean rewrite.

**Core Stack:** Python · PyTorch · FastAPI · Docker · SQL · R · Linux  
**AI & Systems:** Pre-training & SFT · Tool Calling & MCP · ONNX · Qdrant · Ray Serve · Playwright · React  
**Exploring:** Rust

[LinkedIn](https://linkedin.com/in/dhiranjit) · [Hugging Face](https://huggingface.co/Dhiran007) · [Email](mailto:dhiranjitdaimary@gmail.com)
