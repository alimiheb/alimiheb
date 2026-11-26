# Iheb Alimi

**Software Engineer — AI & Backend Systems**

I build AI features that run in production: LLM pipelines and agents, the APIs and data layers behind them, and the cloud infrastructure they ship on. Computer Science engineering graduate (2026), currently working on LLM applications for SaaS and sports-analytics products.

---

### What I work on

- **LLM applications & agents** — natural-language-to-SQL, retrieval and tool-calling agents, prompt and context engineering, streaming assistants
- **Backend services** — Python (FastAPI) and TypeScript (NestJS) APIs, PostgreSQL, event-driven messaging
- **Cloud & delivery** — AWS serverless (Lambda, Bedrock, DynamoDB), Docker, Kubernetes, CI/CD, Terraform
- **Machine learning** — time-series forecasting, computer vision, probabilistic models

### Professional experience

**AI Engineer · B2B SaaS loyalty & engagement platform** — 2026
- Built a **natural-language query pipeline** over the platform's PostgreSQL database for a NestJS backend: intent guard → schema introspection → context assembly → LLM SQL generation (Gemini) → SQL validation → tenant-scoped execution → self-correcting retry.
- Designed the **AWS architecture for an AI analytics and knowledge layer** (text-to-SQL, documentation retrieval, BI synthesis, recommendations): Bedrock Agent Core with Claude for orchestration, Lambda, DynamoDB for session memory and pgvector on the existing PostgreSQL cluster — chosen over container and dedicated-search-cluster alternatives to keep running costs low.
- Built a **business-development intelligence agent** with LangGraph, deployed as its own Lambda, combining web search, platform data, the text-to-SQL service and a similarity/benchmark engine.
- Delivered **LLM workflow automations** in n8n: webhook-triggered data enrichment with public APIs and Gemini, automated document generation through the Google Docs API, and a Slack-integrated lead-scoring agent connected to sales and CRM tools via MCP.
- Wrote technical specifications, architecture diagrams and roadmap documentation for the AI initiatives.

**AI Engineer · AI sports-analytics platform** — 2026
- Maintained a **football match-prediction service** on AWS Lambda (DynamoDB Streams trigger): refactored the Poisson goal model, made an external prediction API the primary source with Poisson as fallback, computed league parameters dynamically from match data and generated analyst-style insights with an LLM.
- Built a **KPI engine** for prediction-model performance, exposed through API endpoints to an internal analytics dashboard, and produced matchday evaluation reports.
- Owned the prompt and surface-handler layer of a **context-aware AI assistant** in the mobile app: SSE streaming endpoint, screen-specific prompt templates, knowledge-graph context enrichment and deterministic thread IDs for multi-turn continuity across screens.
- Building a campaign-strategy agent within a multi-agent marketing system.

### Selected projects

| Project | What it shows | Stack |
|---|---|---|
| [**Reactive loan-processing microservices**](https://github.com/alimiheb/Towards-more-reactive-microservices) | Five services communicating over REST and RabbitMQ behind an nginx gateway, with a live WebSocket view of the message flow | FastAPI · RabbitMQ · nginx · Docker Compose |
| [**Edge-AI ECG monitoring**](https://github.com/alimiheb/ECG-LSTM-forcast-Edge-computing-IOT) | IoT pipeline that cuts sensor bandwidth by 96% and reconstructs the waveform at the edge with BiLSTM + Gaussian Process fusion, with real-time alerts | TensorFlow · MQTT · WebSocket |
| [**Spring Boot → Kubernetes CI/CD**](https://github.com/alimiheb/springboot-CICD-demo) | Jenkins pipeline: Maven build and tests, versioned Docker images, Kubernetes rollout with verification | Jenkins · Docker · Kubernetes |
| [**Horse pose estimation**](https://github.com/alimiheb/HorsePose-YOLOv8) | YOLOv8-pose fine-tuned to a 22-keypoint animal skeleton — pose mAP@50 0.988, 3.3 ms/image | PyTorch · Ultralytics |
| [**SDG 6.4.1 water productivity**](https://github.com/alimiheb/SDG641-Tunisia-Water-Productivity) | Reproducible geospatial pipeline combining satellite data and national statistics, three methods cross-validated | rasterio · geopandas · WaPOR |
| [**Review analytics with LLM recommendations**](https://github.com/alimiheb/Sentiment-Analysis) | Sentiment and topic modelling dashboard with Gemini-generated action points | Streamlit · scikit-learn · Gemini |

More: [LangGraph market-research agent](https://github.com/alimiheb/langgraph-market-research-agent) · [Terraform + GitHub Actions IaC](https://github.com/alimiheb/TP-IaC-local) · [gRPC consensus in Java](https://github.com/alimiheb/PaxosConsensusGUI) · [Spark analytics in Java](https://github.com/alimiheb/ChicagoEnergyUsage-SparkAnalysis) · [LTE network planning](https://github.com/alimiheb/Planification-de-Reseau-4G-Tunisie)

### Tech

| | |
|---|---|
| **Languages** | Python, TypeScript, Java, SQL |
| **AI / ML** | LangGraph, Gemini, Claude, AWS Bedrock, pgvector, TensorFlow/Keras, PyTorch, scikit-learn, Ultralytics YOLO |
| **Backend** | FastAPI, NestJS, Spring Boot, PostgreSQL, DynamoDB, RabbitMQ, MQTT, gRPC, REST, SSE/WebSocket |
| **Cloud & DevOps** | AWS (Lambda, Bedrock, DynamoDB, RDS/Aurora), Docker, Kubernetes, Jenkins, GitHub Actions, Terraform, nginx |
| **Automation & data** | n8n, Apache Spark, pandas, geopandas, Streamlit |

<!--
### Contact
- LinkedIn:
- Email:
- Location:
-->
