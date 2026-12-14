<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,50:0F172A,100:164E63&height=180&section=header&text=Glen%20Rifael%20Situmorang&fontSize=40&fontColor=F8FAFC&fontAlignY=38&animation=fadeIn&desc=AI%20Research%20%26%20Development%20Engineer&descAlignY=60&descSize=17" width="100%" />

<a href="https://github.com/geestg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3500&pause=1000&color=22D3EE&center=true&vCenter=true&width=700&height=55&lines=Artificial+Intelligence+%26+Applied+Research;Agentic+AI+%26+Multi-Agent+Systems;Retrieval-Augmented+Generation;Backend+Engineering+%26+Data+Integration;Computer+Vision+%26+Intelligent+IoT;Building+AI+Systems+for+Real-World+Problems" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/glen-situmorang-1b0b8a301/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:glenstg15@gmail.com">
  <img src="https://img.shields.io/badge/Email-111827?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/geestg?tab=repositories">
  <img src="https://img.shields.io/badge/Repositories-18181B?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"/>
</a>

<br/><br/>

<b>Bali, Indonesia</b> &nbsp; · &nbsp; AI Engineering &nbsp; · &nbsp; Applied Research

<br/><br/>

<a href="#about-me">About</a> &nbsp; · &nbsp;
<a href="#current-work">Current Work</a> &nbsp; · &nbsp;
<a href="#featured-projects">Projects</a> &nbsp; · &nbsp;
<a href="#research">Research</a> &nbsp; · &nbsp;
<a href="#technology-stack">Technology</a> &nbsp; · &nbsp;
<a href="#experience--education">Experience</a>

</div>

---

## About Me

I am an AI Research & Development Engineer with a background in Computer Technology from **Institut Teknologi Del**.

My work focuses on intelligent systems that connect language models, business data, software infrastructure, and physical devices. I am particularly interested in how AI systems retrieve information, coordinate tasks, validate evidence, and support decisions in real operational environments.

I currently work on AI agent development at **GRÜN Resorts & Stilt Studios Group** in Bali, where I develop AI-assisted workflows for hospitality operations, sales, marketing, and business intelligence.

Alongside my professional work, I lead the development of **BTB Smart School** and conduct collaborative research on **DELBot** and **Toba AI**.

### Engineering interests

- Agentic AI and multi-agent orchestration
- Retrieval-Augmented Generation (RAG)
- Large Language Models and inference infrastructure
- AI evaluation, reliability, and evidence validation
- Backend engineering and distributed systems
- Computer vision and intelligent automation
- Internet of Things (IoT) and edge computing

---

## Current Work

### GRÜN AI Office

**Multi-Agent Intelligence Platform for Hospitality**

<img src="https://img.shields.io/badge/Status-Active%20Development-0891B2?style=flat-square" />
<img src="https://img.shields.io/badge/Access-Private%20Repository-334155?style=flat-square&logo=github" />
<img src="https://img.shields.io/badge/Industry-Hospitality-047857?style=flat-square" />

Developing an internal AI platform for **GRÜN Resorts & Stilt Studios Group** that connects specialized AI agents with departmental workflows, reporting systems, and authorized business data sources.

The platform combines cloud-based language models, a Rust backend, Hermes Agent, and Model Context Protocol (MCP) to support structured task execution and source-grounded reporting.

#### Platform Architecture

```mermaid
flowchart TD
    A[GRÜN AI Office] --> B[Hermes Agent]
    B --> C[Sales and Marketing]
    B --> D[Operations and Performance]

    C --> E[Departmental Agents]
    D --> F[Operational Agents]

    E --> G[Model Context Protocol]
    F --> G

    G --> H[Rust Backend]

    H --> I[Data Connectors]
    H --> J[Validation Engine]
    H --> K[Reporting Services]

    I --> L[Authorized Data Sources]
    J --> M[Verified Results]
    K --> N[Departmental Reports]

    style A fill:#0F172A,color:#FFFFFF,stroke:#22D3EE
    style B fill:#164E63,color:#FFFFFF,stroke:#22D3EE
    style C fill:#1E3A8A,color:#FFFFFF,stroke:#60A5FA
    style D fill:#064E3B,color:#FFFFFF,stroke:#34D399
    style H fill:#7C2D12,color:#FFFFFF,stroke:#FB923C
```

#### Departmental Workspaces

| Workspace | Engineering Focus |
| :--- | :--- |
| **Sales & Marketing** | Market intelligence, social media analytics, OTA visibility, rate parity, revenue reconciliation, and reporting |
| **Operations & Performance** | Operational briefings, performance monitoring, departmental reporting, and workflow coordination |
| **Shared Infrastructure** | Agent orchestration, model integration, access isolation, validation, and backend services |

#### Sales & Marketing Agent Scope

| Agent | Responsibility |
| :--- | :--- |
| **OTA Ranking** | Monitor property visibility and search result positioning |
| **Rate Parity** | Compare equivalent public rates across distribution channels |
| **Social Media** | Analyze organic performance across social media platforms |
| **Meta Ads** | Evaluate campaign performance and advertising efficiency |
| **Google Ads** | Monitor paid search performance and conversion metrics |
| **Revenue & Yield** | Reconcile revenue data and support commercial analysis |
| **GRÜN Mail** | Support authorized email classification and draft preparation |
| **Coordinator** | Route requests, coordinate tasks, and consolidate results |

#### Engineering Contributions

- Migrated the backend from Node.js and Express to Rust using Axum and Tokio.
- Integrated Hermes Agent with cloud-based language model inference.
- Connected AI agents to backend services through MCP.
- Established separate departmental profiles, conversation histories, credentials, and tool permissions.
- Developed deterministic validation rules for hotel rate parity.
- Conducted OTA ranking observations using controlled search conditions.
- Validated LinkedIn analytics against official exports and Windsor.ai data.
- Implemented safeguards against unsupported numerical claims in generated reports.
- Established isolated development workflows across two computing environments.
- Designed reporting workflows that preserve data provenance and incomplete verification statuses.

#### Integration Progress

| Component | Status |
| :--- | :--- |
| Rust Backend | Implemented |
| Hermes Agent Integration | Implemented |
| Cloud LLM Integration | Configured |
| Departmental Workspace Isolation | Tested |
| MCP Tool Integration | Tested |
| Google Drive Reporting | Pilot validated |
| Windsor.ai Integration | LinkedIn pilot validated |
| SerpApi Integration | Pilot tested |
| OTA Ranking | Initial observations completed |
| Rate Parity Validation | Implemented and tested |
| Revenue Reconciliation | Partial verification |
| Social Media Analytics | Integration in progress |
| Operations Briefing | Pilot development |

#### Technology

`Rust` `Axum` `Tokio` `Hermes Agent` `MCP` `OpenAI API` `Python` `JavaScript` `Vite` `Google Drive API` `Windsor.ai` `SerpApi` `Git` `Linux` `WSL`

> Internal company project. Source code, credentials, operational data, and proprietary business configurations remain private.

---

## Featured Projects

### 01. DELBot

**Academic Research Assistant · Retrieval-Augmented Generation**

<img src="https://img.shields.io/badge/Research-Ongoing-0891B2?style=flat-square"/>
<img src="https://img.shields.io/badge/Focus-RAG%20%26%20LLMs-7C3AED?style=flat-square"/>

Developed during my AI Research & Development internship at the **IT Del AI Research Center**.

DELBot is a conversational academic repository assistant designed to improve access to institutional research documents through semantic retrieval, structured catalog queries, and evidence-based responses.

#### Research Corpus

| Dataset | Records |
| :--- | ---: |
| Full-text academic documents | 136 |
| Abstract and metadata records | 1,162 |
| **Total academic records** | **1,298** |

#### Key Contributions

- Developed a retrieval-augmented generation pipeline.
- Integrated locally hosted Qwen3-30B-A3B inference.
- Implemented semantic retrieval using vector databases.
- Combined structured catalog queries with document retrieval.
- Developed source citation and conversation history mechanisms.
- Restricted answers according to available document evidence.
- Conducted retrieval and response evaluation using Ragas.

#### Retrieval Workflow

```mermaid
flowchart LR
    A[User Query] --> B[Query Processing]
    B --> C[Semantic Retrieval]
    B --> D[Catalog Search]
    C --> E[Evidence Selection]
    D --> E
    E --> F[LLM Inference]
    F --> G[Answer and Citations]

    style A fill:#0F172A,color:#FFFFFF,stroke:#22D3EE
    style E fill:#164E63,color:#FFFFFF,stroke:#22D3EE
    style G fill:#064E3B,color:#FFFFFF,stroke:#34D399
```

`Python` `FastAPI` `Qdrant` `Qwen3` `React` `TypeScript` `Ragas` `RAG`

[Explore Repository ↗](https://github.com/geestg/delbot)

---

### 02. BTB Smart School

**Integrated Education Management Platform**

<img src="https://img.shields.io/badge/Role-Project%20Team%20Lead-2563EB?style=flat-square"/>
<img src="https://img.shields.io/badge/Status-In%20Development-0891B2?style=flat-square"/>

Leading the development of an integrated digital education platform for students, teachers, academic staff, and parents.

The platform brings together academic management, learning services, and administrative workflows through role-based access.

#### Core Modules

| Module | Scope |
| :--- | :--- |
| Academic Portal | User accounts, classes, subjects, and academic periods |
| Learning Management | Learning materials and course delivery |
| Assignment Management | Submissions, grading, feedback, and revisions |
| Digital Library | Catalog, circulation, inventory, and digital resources |
| Curriculum | Academic planning and progress monitoring |
| Examination System | Question banks, assessments, and result management |
| Counseling | Student records and disciplinary workflows |
| Parent Portal | Authorized access to student academic information |

A source-grounded learning assistant is planned following the implementation of the core educational services.

[Explore Repository ↗](https://github.com/geestg/btb-smart-sch)

---

### 03. Toba AI

**Multi-Agent Tourism Recommendation System**

<img src="https://img.shields.io/badge/Research-Ongoing-0891B2?style=flat-square"/>
<img src="https://img.shields.io/badge/Domain-Smart%20Tourism-047857?style=flat-square"/>

Co-developed a conversational tourism assistant for the Lake Toba region in Indonesia.

The project explores how specialized AI agents can coordinate travel recommendations while accounting for geographical constraints and traveler preferences.

#### Key Features

- Personalized destination recommendations
- Accommodation and culinary recommendations
- Conversational itinerary planning
- Interactive geographical visualization
- Multi-agent recommendation workflows
- Research into route feasibility and destination impact

The research examines travel planning across geographically complex destinations, including road transportation and lake crossings.

`Python` `FastAPI` `React` `Multi-Agent Systems` `Geospatial Data`

[Explore Repository ↗](https://github.com/geestg/toba-ai)

---

### 04. Goldfish AI

**Computer Vision and IoT-Based Aquaculture Automation**

<img src="https://img.shields.io/badge/Type-Capstone%20Project-2563EB?style=flat-square"/>
<img src="https://img.shields.io/badge/Domain-Computer%20Vision%20%26%20IoT-047857?style=flat-square"/>

Developed an intelligent aquaculture prototype that combines computer vision, mobile image acquisition, web-based monitoring, and physical feeding automation.

The system uses pose estimation to detect goldfish and estimate their body length through head and tail keypoints.

#### System Architecture

```mermaid
flowchart LR
    A[Android Camera] --> B[Image Processing]
    B --> C[YOLOv8 Pose]
    C --> D[Fish Detection]
    C --> E[Length Estimation]
    D --> F[Monitoring Backend]
    E --> F
    F --> G[Web Dashboard]
    F --> H[MQTT]
    H --> I[ESP32 Feeder]

    style A fill:#0F172A,color:#FFFFFF,stroke:#22D3EE
    style C fill:#164E63,color:#FFFFFF,stroke:#22D3EE
    style I fill:#064E3B,color:#FFFFFF,stroke:#34D399
```

#### Model Validation

| Evaluation Metric | Selected Checkpoint |
| :--- | ---: |
| Bounding Box mAP@50 | **0.977** |
| Pose Keypoint mAP@50 | **0.982** |

These metrics describe detection and pose estimation performance on the validation set. Physical length estimation and feeding accuracy require separate evaluation.

#### Implementation

- Fish detection and counting
- Head and tail keypoint estimation
- Android camera integration
- Automated feeding through MQTT
- ESP32 hardware control
- Web-based monitoring

`YOLOv8-Pose` `PyTorch` `Python` `Flask` `React` `Kotlin` `CameraX` `MQTT` `ESP32`

[Main Repository ↗](https://github.com/geestg/goldfish-ai) ·
[Detection Model ↗](https://github.com/geestg/Goldfish-Size-and-Count-Detection-Using-YOLOv8) ·
[Web Application ↗](https://github.com/geestg/goldfish-web)

---

### 05. AI Agent System

**Personal AI Workspace and Workflow Automation**

Developed a modular AI assistant prototype that explores task delegation, local inference, and tool integration.

A coordinator interprets user requests and distributes tasks across specialized assistants using a planner–executor workflow.

#### Prototype Scope

- Local language model inference
- Task planning and delegation
- Modular agent architecture
- Local file access
- Outlook review workflows
- WhatsApp workflow experiments
- Web-based agent monitoring

`Node.js` `JavaScript` `Ollama` `Local LLMs` `Agent Orchestration`

[Explore Repository ↗](https://github.com/geestg/ai-agent)

---

## Research

My research focuses on evaluating intelligent systems across document retrieval, recommendation systems, computer vision, and real-world automation.

I am the first author of two ongoing collaborative studies.

| Research Project | Research Focus | Status |
| :--- | :--- | :--- |
| **DELBot** | Evidence-grounded academic retrieval and conversational reliability | Ongoing |
| **Toba AI** | Multi-agent itinerary feasibility and destination impact | Ongoing |
| **Goldfish AI** | Pose estimation and computer vision for aquaculture automation | Capstone completed |

### Research Interests

- Retrieval accuracy and contextual relevance
- Hallucination detection and mitigation
- Agent coordination and task delegation
- Evaluation of LLM-generated responses
- Human-in-the-loop AI systems
- Multimodal intelligence
- Applied computer vision
- Intelligent decision support systems

---

## Technology Stack

### Artificial Intelligence & Machine Learning

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,opencv&theme=dark" />
</p>

<p>
  <img src="https://img.shields.io/badge/OpenAI-111827?style=for-the-badge&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/Ollama-111827?style=for-the-badge&logo=ollama&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hugging_Face-111827?style=for-the-badge&logo=huggingface&logoColor=FFD21E"/>
  <img src="https://img.shields.io/badge/YOLO-111827?style=for-the-badge&logo=yolo&logoColor=00FFFF"/>
  <img src="https://img.shields.io/badge/Qdrant-111827?style=for-the-badge&logo=qdrant&logoColor=DC244C"/>
</p>

`Agentic AI` `RAG` `MCP` `LLMs` `Semantic Search` `Vector Databases` `Ragas` `MediaPipe` `DeepFace` `Pose Estimation`

### Backend Engineering

<p>
  <img src="https://skillicons.dev/icons?i=rust,python,fastapi,flask,nodejs,express,php,laravel&theme=dark" />
</p>

`Axum` `Tokio` `REST APIs` `Asynchronous Programming` `API Integration` `Server-Sent Events`

### Frontend & Mobile Development

<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,vue,ts,js,html,css,tailwind,kotlin,androidstudio&theme=dark" />
</p>

`Vite` `CameraX` `Responsive Design` `Interactive Dashboards`

### Databases & Data Infrastructure

<p>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,sqlite,supabase,firebase&theme=dark" />
</p>

`Qdrant` `ChromaDB` `MariaDB` `Data Validation` `Data Integration`

### Infrastructure & DevOps

<p>
  <img src="https://skillicons.dev/icons?i=linux,ubuntu,docker,git,github,githubactions,bash,nginx,vercel&theme=dark" />
</p>

`WSL` `CI/CD` `HPC Environments` `Infrastructure as Code` `OpenTofu`

### Embedded Systems & IoT

<p>
  <img src="https://skillicons.dev/icons?i=arduino,cpp,c&theme=dark" />
</p>

`ESP32` `MQTT` `Sensor Integration` `Hardware Automation` `Edge Computing`

---

## Experience & Education

| Period | Position | Organization |
| :--- | :--- | :--- |
| Dec 2026 – Present | AI Agent Development | GRÜN Resorts & Stilt Studios Group |
| 2026 – Present | Project Team Lead | BTB Smart School |
| Feb – Aug 2026 | AI Research & Development Intern | IT Del AI Research Center |
| Sep 2024 – Aug 2025 | Vice Chairman | HIMATEK, Institut Teknologi Del |
| Aug 2026 | Diploma III in Computer Technology | Institut Teknologi Del |

### Community & Academic Activities

- Organizing Committee — AI Hackathon IT Del
- Organizing Committee — AI Bootcamp IT Del × Epsindo
- Volunteer — Bebras Challenge
- Collaborative Research — Academic Information Retrieval
- Collaborative Research — Intelligent Tourism Systems

---

## Repository Directory

<details>
<summary><b>01 · Artificial Intelligence & Agent Systems</b></summary>

<br/>

| Repository | Area |
| :--- | :--- |
| [DELBot](https://github.com/geestg/delbot) | Academic retrieval and RAG |
| [Toba AI](https://github.com/geestg/toba-ai) | Multi-agent tourism |
| [AI Agent System](https://github.com/geestg/ai-agent) | Agent orchestration |
| [Academic AI](https://github.com/geestg/ACADEMIC-AI) | Academic AI experiments |
| [Del Campus AI](https://github.com/geestg/del-campus-ai) | Campus AI |
| [Library AI](https://github.com/geestg/library-ai) | Library assistant experiments |
| [Chatbot AI](https://github.com/geestg/chatbot_AI-) | Conversational AI |
| [Personal Assistant](https://github.com/geestg/asisten-glen) | Personal automation |

</details>

<details>
<summary><b>02 · Computer Vision & Intelligent Aquaculture</b></summary>

<br/>

- [Goldfish AI](https://github.com/geestg/goldfish-ai)
- [Goldfish CV IoT](https://github.com/geestg/goldfish_cv_iot)
- [Goldfish Size and Count Detection](https://github.com/geestg/Goldfish-Size-and-Count-Detection-Using-YOLOv8)
- [Goldfish Feeder System](https://github.com/geestg/goldfish_feeder_system)
- [Goldfish Web](https://github.com/geestg/goldfish-web)
- [Goldfish](https://github.com/geestg/goldfish)
- [eFishery Computer Vision](https://github.com/geestg/eFishery-cv)
- [Automatic Feeder](https://github.com/geestg/IoT-based-Automatic-Feeder-eFeeder-)
- [PA eFeeder](https://github.com/geestg/PA_Efeeder)
- [Automatic Feeding System Using IoT and Computer Vision](https://github.com/geestg/Sistem-Pemberian-Pakan-Ikan-Otomatis-Menggunakan-Sistem-IoT-dan-Computer-Vision)

</details>

<details>
<summary><b>03 · Computer Vision & Human Interaction</b></summary>

<br/>

- [AI-Based Face Recognition Attendance](https://github.com/geestg/AI-Based-Face-Recognition-Attendance-System)
- [Hand and Facial Expression Control](https://github.com/geestg/Hand-Facial-Expression-Control-using-Python-and-MediaPipe)
- [YOLO Face Detection](https://github.com/geestg/deteksi_wajah_yolo)
- [YOLOv8 3D Project](https://github.com/geestg/yolov8_3d_project)
- [YOLOv8s](https://github.com/geestg/yolov8s)
- [Face Particle](https://github.com/geestg/face-particle)

</details>

<details>
<summary><b>04 · Backend Engineering & Infrastructure</b></summary>

<br/>

- [Flask CI/CD with Docker and Railway](https://github.com/geestg/FlaskApp-CI-CD-with-Docker-Railway-Deployment)
- [MariaDB OpenTofu](https://github.com/geestg/mariadb-opentofu)
- [Server Performance Stats](https://github.com/geestg/server-performance-stats)
- [Log Archive Tool](https://github.com/geestg/log-archive-tool)
- [NGINX Log Analyser](https://github.com/geestg/nginx-log-analyser)
- [GitHub Pages Deployment](https://github.com/geestg/github-pages-deployment)
- [Backend Code Test](https://github.com/geestg/juicebox-code-test-backend)
- [Fullstack](https://github.com/geestg/fullstack)

</details>

<details>
<summary><b>05 · Web, Mobile & Educational Platforms</b></summary>

<br/>

- [BTB Smart School](https://github.com/geestg/btb-smart-sch)
- [Portfolio](https://github.com/geestg/portfolio)
- [Personal Website](https://github.com/geestg/glensitumorang)
- [Weather App](https://github.com/geestg/WeatherApp)
- [Crypto App](https://github.com/geestg/CryptoApp)
- [Task Management Firebase](https://github.com/geestg/task-management-firebase)
- [Birthday Cinematic](https://github.com/geestg/birthday-cinematic)
- [PHP MVC](https://github.com/geestg/PHPMVC)
- [Object-Oriented PHP](https://github.com/geestg/OOP-Menggunakan-PHP)
- [SITTA](https://github.com/geestg/Tugas1_SITTA)
- [SITTA Learning Materials](https://github.com/geestg/sitta-praktik-bahan-ajar-UT)
- [Vue Practice II](https://github.com/geestg/tugas2-vue-ut)
- [Vue Practice III](https://github.com/geestg/tugas3-vue-ut)
- [TypeScript Practice](https://github.com/geestg/ts-praktik-UT)

</details>

<br/>

[View All Public Repositories →](https://github.com/geestg?tab=repositories)

---

## GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=geestg&show_icons=true&hide_border=true&bg_color=0D1117&title_color=22D3EE&icon_color=22D3EE&text_color=CBD5E1&rank_icon=github" />

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=geestg&layout=compact&hide_border=true&bg_color=0D1117&title_color=22D3EE&text_color=CBD5E1&langs_count=8" />

<br/><br/>

<img width="90%" src="https://streak-stats.demolab.com?user=geestg&theme=github-dark-blue&hide_border=true&background=0D1117&ring=22D3EE&fire=22D3EE&currStreakLabel=22D3EE" />

<br/><br/>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=geestg&bg_color=0D1117&color=94A3B8&line=22D3EE&point=FFFFFF&area=true&area_color=164E63&hide_border=true&custom_title=Contribution%20Activity" />

</div>

---

## Engineering Philosophy

> I build intelligent systems with a simple principle: every automated decision should have a traceable source, a measurable outcome, and a clear boundary of responsibility.

My long-term goal is to develop reliable AI systems that connect research, software engineering, and practical applications across industries.

---

<div align="center">

### Let's Connect

Interested in collaborative research, AI engineering, intelligent automation, and meaningful software projects.

<br/>

<a href="https://www.linkedin.com/in/glen-situmorang-1b0b8a301/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:glenstg15@gmail.com">
  <img src="https://img.shields.io/badge/Contact_Me-111827?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,50:0F172A,100:164E63&height=110&section=footer" width="100%"/>

</div>
