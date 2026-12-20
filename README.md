<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
    <img alt="Shubh Sareen, Applied AI and ML Systems at IIT Bombay" src="assets/header-light.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://www.shubhsareen.com/">shubhsareen.com</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/shubhsareen/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:shubhsareen@iitb.ac.in">shubhsareen@iitb.ac.in</a>
</p>

IIT Bombay undergrad and AI/ML Team Lead. I let models handle text and move brittle tasks like geometry, ranking, layout extraction, and KV memory into small checked programs.

### Selected Systems

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/ShubhSarin/nanoserve">NanoServe</a></strong><br/>
      <sub>From-scratch LLM inference engine · &lt;4% KV waste</sub><br/><br/>
      Pure-PyTorch Qwen2.5 serving loop (&lt;1,500 lines) with 16-token PagedAttention, Merkle prefix caching, ragged continuous batching, speculative decoding, and an OpenAI-compatible SSE server.<br/><br/>
      <sub>PyTorch · PagedAttention · FastAPI</sub>
    </td>
    <td width="50%" valign="top">
      <strong>Autonise</strong> &nbsp;·&nbsp; <a href="https://autonise.com/doubts">Doubts ↗</a> &nbsp;·&nbsp; <a href="https://github.com/ShubhSarin/doclayout-finetune">YOLO</a><br/>
      <sub>Applied ML Internship · 95% lower cost · 96.1% mAP50</sub><br/><br/>
      Replaced raw SVG with Python/Matplotlib helpers and RDKit, shipped pairwise difficulty ranking, and fine-tuned YOLOv10 on 33K exam pages (88.9% mAP50-95) with human box review.<br/><br/>
      <sub>Qwen · RDKit · YOLOv10 · Django · MongoDB</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/AIML-IITB/Glance">Glance</a></strong><br/>
      <sub>Hybrid-AI repair guide · IITB AI/ML Team · 78 tests</sub><br/><br/>
      Built for Firebase #BuildHybridAI. Cloud Gemini maps parts and steps from one ephemeral photo; bge-small + BM25 and Gemini Nano answer locally with Kokoro-82M voice (1/20 false rechecks).<br/><br/>
      <sub>TypeScript · Gemini Nano · BM25 · Capacitor</sub>
    </td>
    <td width="50%" valign="top">
      <strong>DocLens</strong><br/>
      <sub>PDF reader with grounded bounding-box citations</sub><br/><br/>
      Connects FastAPI and React to MinerU 4, local Qwen2VL, FormulaNet, SLANet+, and LanceDB hybrid search. Maps fractional detections to PDF point coordinates for zoom-stable SVG overlays.<br/><br/>
      <sub>MinerU 4 · LanceDB · FastAPI · React</sub>
    </td>
  </tr>
</table>

<details>
  <summary>More systems &amp; architecture diagrams</summary>
  <br/>
  <ul>
    <li><a href="https://github.com/ShubhSarin/omnimemory"><strong>OmniMemory</strong></a>: Local graph memory MCP server combining SQLite FTS5 BM25, CPU ONNX embeddings, and NetworkX PageRank (&lt;15 ms/query, 0 GPU VRAM).</li>
    <li><a href="https://github.com/ShubhSarin/youtube-study-helper"><strong>YouTube Study Helper</strong></a> (<a href="https://yt-helper.shubhsareen.com">live</a>): Playlist RAG study assistant with per-video fault isolation, LRU embedding cache, and OpenRouter/Gemini failover on Azure Container Apps.</li>
    <li><strong>Info Me</strong> (Research Intern): Two-stage article recommender for sparse reading history using reading-time weighted retrieval and split local Llama 3B reranking.</li>
    <li><a href="https://github.com/ShubhSarin/FraudRadar-WiDS26"><strong>FraudRadar</strong></a> &amp; <a href="https://github.com/ShubhSarin/WIDS-2025-Agentic-AI"><strong>Agentic AI</strong></a>: Continuous-time temporal graph networks for fraud detection, plus LangGraph and Google ADK multi-agent state machines.</li>
  </ul>
  <br/>
  <p><strong>YouTube Study Helper: Architecture</strong></p>
  <img src="assets/youtube-study-helper-architecture.png" alt="YouTube Study Helper Architecture" width="100%" />
  <br/><br/>
  <p><strong>Autonise: 16-Tool Geometry DSL Compiler</strong></p>
  <img src="assets/geometry-compiler-dsl.png" alt="Programmatic SVG and Geometry DSL Compiler" width="100%" />
  <br/><br/>
  <p><strong>Autonise: DocLayout-YOLO Digitization Pipeline</strong></p>
  <img src="assets/doclayout-yolo-pipeline.png" alt="DocLayout-YOLO Segmentation and Ingestion Pipeline" width="100%" />
</details>

### Background &amp; Stack

- **Now**: AI/ML Team Lead @ **IIT Bombay** · Incoming Applied AI Intern @ **Piramal Finance** (Summer 2027)
- **Previously**: Research &amp; Engineering Intern @ **Autonise** (Bengaluru) · Research Intern @ **Info Me**
- **Stack**: Python · C++ · TypeScript · SQL · PyTorch · YOLOv10 · MinerU · FastAPI · Django · React · Docker · Linux
