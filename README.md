<!--
  Profile README for github.com/abdallah1097
  Paste this into the README.md of the abdallah1097/abdallah1097 repository.
  One TODO left (the GraphDrive paper link). Delete these comments when done.
-->

# Hi, I'm Abdallah WallyAllah

**Senior AI Engineer · Agentic AI, RAG & Computer Vision**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abdallahwallyallah-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdallahwallyallah/)
[![Email](https://img.shields.io/badge/Email-abdallah.wallyallah97%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:abdallah.wallyallah97@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-abdallah1097.github.io-222222?logo=githubpages&logoColor=white)](https://abdallah1097.github.io)

I take AI systems from prototype to reliable, monitored production: **agentic workflows, retrieval-augmented generation (RAG) and real-time video analytics**. My focus is private, on-premise deployment of open-weight LLMs.

📍 Muscat, Oman · 🎓 MSc in Artificial Intelligence, Cairo University · 📄 2 papers on autonomous-driving AI · 🗣️ Arabic & English

---

### Impact at a glance

Most of my production work lives in private company repositories. Here is what it added up to:

- 🤖 **50–70% of support requests resolved autonomously** by LangGraph agents using 7+ tools, cutting response time from hours to minutes
- 🔎 **70%+ less time to find information**, with semantic search over 10,000+ bilingual Arabic/English documents (Qdrant, multi-tenant)
- 📚 **30% fewer routine internal requests** through an enterprise RAG assistant (hybrid BM25 + dense search, cross-encoder re-ranking)
- ⚡ **4.5× real-time throughput (3 → 14 video streams)** on Triton, TensorRT and DeepStream with QAT and INT8 calibration
- 🎥 **20–50 production cameras** running safety-compliance video analytics at 90%+ precision
- 🏭 **96% fewer redundant frames, 66% less annotation time, 3× faster training and 50% faster model releases** from an automated data engine

---

### Experience

**Senior AI Engineer at Onsor**, Muscat · *Aug 2026 – present*
Fully on-premise agentic AI: LangGraph pipelines on locally hosted, quantized open-weight LLMs (llama.cpp, Ollama, vLLM; GGUF, AWQ and GPTQ quantization), distributed multi-agent systems with MCP-based tool access, and releases gated by automated evaluations.

**Senior AI Engineer at Esbaar**, Muscat · *Sep 2023 – Aug 2026*
Took generative AI and computer vision systems from prototype to production: multi-tool agents, semantic search, RAG, a text-to-SQL analytics agent, LLMOps (RAGAS, LLM-as-a-judge, CI regression tests), guardrails against prompt injection and PII leaks, real-time video analytics and GPU inference optimization.

**Earlier:** AI Research Assistant at OneLab (breast-cancer detection on low-power FPGA edge devices, INT8) · ML Intern at Valeo R&D (LiDAR–camera sensor fusion) · AI/Software Intern at SALEC Systems (few-shot face recognition, 92%+ accuracy)

---

### Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**TrOCR from scratch**](https://github.com/abdallah1097/TrOCR_Project) | Transformer OCR for Arabic text, written from scratch with a Django UI and ONNX / TensorRT export | TensorFlow · Transformers · OpenCV · Django |
| [**Jira AI Assistant**](https://github.com/ahmedshaaban97/jira_ai_assistant) *(contributor)* | Multi-agent "AI product manager" that plans an epic's backlog, assigns work and writes it to Jira, reviewed by a guardrail agent | crewAI · tool-calling · Gradio |
| [**RL Chrome Dino**](https://github.com/abdallah1097/RL_Chrome_Dino) | Reinforcement-learning agent that learns to play the Chrome Dino game | PyTorch · Selenium |
| [**LangChain Customer Assistant**](https://github.com/abdallah1097/LangChain_Customer_Assistance) | Conversational assistant that helps restaurant customers pick a meal | LangChain · LLMs |

**Open-source contributions:** TensorBoard support and gradient clipping for [pytorch-ner](https://github.com/dayyass/pytorch-ner) · pawn promotion and FEN fixes for [chess.com-bot](https://github.com/jsun1590/chess.com-bot) · scripts for [Rotten-Scripts](https://github.com/HarshCasper/Rotten-Scripts)

---

### Research

- **GraphDrive: Graph-Aided Decision-Making for Autonomous Vehicles**, IEEE ICCA 2025 *(MSc thesis)* <!-- TODO: add paper link -->
  An interpretable Graph Attention Network for driving decisions: **+14.6% decision accuracy** and **+9.2% path precision** on DriveCoT at about 17 FPS, with 87% of edge-case errors traceable through its attention maps.
- **TimeFusionNet for End-to-End Self-Driving Cars**, NILES 2023 · [paper](https://ieeexplore.ieee.org/abstract/document/10296712/)
  Temporal LiDAR–camera fusion for imitation learning: **12–40% better decision accuracy** on the CoRL17 benchmark in CARLA at about 20 FPS.
- 🏆 BSc graduation project ranked among the **Top 25 in the Middle East** (Dell Envision the Future)

---

### Tech stack

**Agentic AI:** LangGraph · LangChain · multi-agent systems · MCP · function calling · human-in-the-loop
**RAG & GenAI:** embeddings · Qdrant · FAISS · hybrid search and re-ranking · text-to-SQL · LoRA / QLoRA fine-tuning
**LLMOps:** LangSmith · RAGAS · LLM-as-a-judge · guardrails · observability · cost optimization
**Local LLMs:** vLLM · Ollama · llama.cpp · GGUF / AWQ / GPTQ quantization · on-premise and edge deployment
**Computer vision:** YOLO · detection, segmentation and tracking · face recognition · video analytics · OpenCV
**Inference:** NVIDIA Triton · TensorRT · DeepStream · GStreamer · ONNX · QAT · INT8 calibration
**Engineering:** Python · PyTorch · TensorFlow · Hugging Face · SQL · FastAPI · Docker · CI/CD · MLflow · DVC · Prometheus / Grafana

**Certifications:** NVIDIA (Real-Time Video AI; LLM Application Development) · DeepLearning.AI (Generative AI with LLMs; Deep Learning Specialization) · Hugging Face (AI Agents) · Stanford Machine Learning
