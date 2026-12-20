<p align="center">
  <img src="assets/header.svg" alt="Shubh Sareen — AI/ML Team Lead at IIT Bombay" width="100%" />
</p>

<p align="center">
  <a href="https://www.shubhsareen.com/">Portfolio</a> &nbsp;·&nbsp;
  <a href="mailto:shubhsareen@iitb.ac.in">Email</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/shubhsareen/">LinkedIn</a>
</p>

I build AI systems that survive production: retrieval, document extraction, and LLM pipelines where the fragile parts live in deterministic code, not in a longer prompt.

Third-year undergrad at IIT Bombay. I co-lead the institute's AI/ML team, shipped applied ML at Autonise and Info Me, and am joining Piramal Finance as an Applied AI Intern in Summer 2027.

> **Deterministic code at the center, models at the edge.**

## Selected work

### [YouTube Study Helper](https://github.com/ShubhSarin/youtube-study-helper) · [live app](https://yt-helper.shubhsareen.com)

Production RAG platform that turns full YouTube course playlists into chapter notes, flashcards, and quizzes. Fault-tolerant ingestion across five transcript failure modes, failover between OpenRouter and Gemini, and a three-stage hallucination filter.

`Python` · `FastAPI` · `React 19` · `Azure Container Apps`

<details>
<summary>Architecture</summary>
<br/>
<img src="assets/youtube-study-helper-architecture.png" alt="YouTube Study Helper architecture" width="100%" />
</details>

### [NanoServe](https://github.com/ShubhSarin/nanoserve)

An LLM serving engine built from scratch. Replaces `model.generate()` with explicit KV-cache management: paged attention, a Merkle-chained prefix cache, continuous batching, speculative decoding, and an OpenAI-compatible SSE server.

`PyTorch` · `CUDA` · `KV cache` · `Speculative decoding`

### Programmatic SVG & Geometry Compiler

*Autonise · 2026*

Stopped asking LLMs to guess coordinates. A 16-tool geometry DSL constrains the model to a topological constraint graph, and a deterministic NumPy + Matplotlib compiler turns it into clean vector SVGs — cutting diagram failures from ~60% to 0% and API cost by ~95%.

`LLM → IR` · `NumPy` · `Matplotlib`

<details>
<summary>Pipeline</summary>
<br/>
<img src="assets/geometry-compiler-dsl.png" alt="Programmatic SVG and geometry DSL compiler" width="100%" />
</details>

### [DocLayout-YOLO](https://github.com/ShubhSarin/doclayout-finetune)

Fine-tuned YOLOv10m on 33k synthetic exam pages for **96.1% mAP50 / 88.9% mAP50-95** figure extraction, and traced a float16 export bug that was silently zeroing DFL gradients. Runs inside a two-collection MongoDB pipeline with human review.

`PyTorch` · `YOLOv10` · `OCR`

<details>
<summary>Pipeline</summary>
<br/>
<img src="assets/doclayout-yolo-pipeline.png" alt="Exam paper digitization pipeline" width="100%" />
</details>

<details>
<summary>Also building</summary>

- [FromMathToMagic](https://github.com/ShubhSarin/FromMathToMagic) — 13-week curriculum deriving diffusion models from first principles.
- [WIDS-2025-Agentic-AI](https://github.com/ShubhSarin/WIDS-2025-Agentic-AI) — LangGraph state machines and Google ADK agent patterns.
- [omnimemory](https://github.com/ShubhSarin/omnimemory) — local temporal graph memory and MCP server for autonomous agents.
- [FraudRadar-WiDS26](https://github.com/ShubhSarin/FraudRadar-WiDS26) — continuous-time temporal graph networks for fraud detection.

</details>

## Stack

**Languages** — Python · C++ · TypeScript · SQL  
**ML** — PyTorch · Transformers · LangGraph · YOLOv10 · CUDA  
**Product & infra** — FastAPI · React · MongoDB · Docker · Azure Container Apps · Linux
