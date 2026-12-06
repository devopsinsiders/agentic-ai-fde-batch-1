# 007. 🌐 LLM is an API Call: Artifacts, Runtimes & Inference Endpoints 🔌

**Date:** December 6, 2026 📅  
**Session:** 007 🎓  
**Batch:** Agentic AI & Forward Deployed Engineering (FDE) – Batch 1 🏆  
**Source Reference:** [`diagram.pdf`](file:///c:/DevOpsInsiders/AgenticAIBatch1/agentic-ai-fde-batch-1/ClassNotes/007.LLMisaAPICall-06-12-2026/diagram.pdf) 📊  

---

## 1. 🔄 Recap: From Training Data to an LLM Artifact 🧠

Before we can call an LLM over an API, it goes through the foundational training pipeline:

```mermaid
flowchart LR
    Data["📚 Bahut Sara Data"] --> Algo["⚙️ Training Algorithm<br/><i>Tokenization → Vector Embeddings →<br/>Attention → Transformers → Feed-Forward NN</i>"]
    Algo --> Artifact["💾 .pkl / .safetensors<br/><b>LLM Model File</b>"]
```

### Major Foundation Model Families
| Provider 🏢 | Model Families 🤖 |
| :--- | :--- |
| **OpenAI** | GPT-luna, GPT-astra |
| **Anthropic** | Opus, Sonnet, Fable |
| **Google** | Hydrogen, Carbon |
| **AWS** | Bedrock Titan |

---

## 2. 🛠️ How Do We Use an LLM? (*"LLM Kaise Use Karte Hai?"*) 🚀

There are three primary ways an AI Engineer / FDE consumes LLMs in practice:
1. 💻 **Local Lightweight Execution:** Use **Ollama** to pull and run lightweight open-weight LLMs directly on your own computer.
2. ⚡ **High-Speed Inference APIs:** Use **Groq APIs** for ultra-low-latency LLM inference.
3. ☁️ **Managed Cloud Platforms:** Consume enterprise endpoints via **Azure Foundry**, **AWS Bedrock**, **Google AI Studio**, **OpenAI API**, and **Anthropic API**.

---

## 3. 📦 The Universal DevOps Analogy: Artifacts & Runtimes 🖥️

To understand how an LLM is hosted and served, compare it to standard web and backend software deployment. **Every application compiles/trains into an artifact file, which requires a specialized runtime server to serve users:**

```mermaid
flowchart LR
    subgraph Web["Frontend (React)"]
        R1["⚛️ React Code"] -->|build| R2["📄 HTML, CSS, JS<br/><i>(Artifact Files)</i>"] --> R3["🟩 nginx<br/><i>56.54.56.21</i>"]
    end
    subgraph Backend["Backend (Java)"]
        J1["☕ Java Code"] -->|build| J2["📦 .war<br/><i>(Artifact File)</i>"] --> J3["🐱 Tomcat<br/><i>56.54.56.25</i>"]
    end
    subgraph AI["AI / LLM (Python)"]
        A1["🐍 Training Data +<br/>Python Code"] -->|train| A2["💾 .pkl / .safetensors<br/><i>(Artifact File)</i>"] --> A3["🦙 Ollama / ⚡ vLLM<br/><i>56.54.56.25</i>"]
    end
```

| Stack 🏗️ | Source Input 📥 | Build / Train Output (Artifact) 📦 | Serving Runtime Software ⚙️ |
| :--- | :--- | :--- | :--- |
| **Frontend** | React Source Code | `HTML`, `CSS`, `JS` | **nginx** |
| **Backend** | Java Source Code | `.war` | **Tomcat** |
| **AI / LLM** | Training Data + Python Training Script | `.pkl` / `.safetensors` | **Ollama / vLLM** |

---

## 4. 💻 Running a Model: The 3 Core Requirements 🔑

If you want to host and access a model (*"Model ko access karna hai?"*), you always need **three things**:

1. 🖥️ **Hardware (`Ek Computer Chahiye`):** A machine with sufficient compute—LLM inference is a **High GPU Intensive Job**.
2. ⚙️ **Inference Runtime (`Ollama / vLLM`):** The serving engine that loads the weights into memory and exposes an interface.
3. 💾 **Model Artifact:** The actual weight file (e.g., `Gemini Gemma 4 .safetensors` — ~`8 GB`).

```text
[ User Input ] ──> [ Ollama + (Gemini Gemma 4.safetensors - 8 GB) ] ──> [ Predicted Output ]
```

---

## 5. ☁️ Cloud Hosting, REST APIs & Token-Based Billing 💳

Because running large models locally requires heavy GPUs, **Cloud Providers** host the server (`54.56.21.23`) with **Ollama / vLLM** and the model artifact (`Gemini Gemma 4.safetensors`), exposing it over a **REST API endpoint**:

```mermaid
flowchart LR
    Client["💻 Client"] -->|JSON Request| API["🌐 REST API Endpoint<br/>54.56.21.23/api/generate"]
    API --> Server["🖥️ Cloud Server (54.56.21.23)<br/>Ollama / vLLM + Gemma 4 (8 GB)"]
    Server -->|Track Input & Output Tokens| Billing["💳 Token-Based Billing"]
    Server -->|JSON Response| Client
```

### 5.1 Just Like Any 3-Tier Backend API (NextOps Comparison) 🔗
An LLM API works identically to a standard microservice REST API like **NextOps**:

| System | Architecture | Endpoint | Input | Output |
| :--- | :--- | :--- | :---: | :---: |
| **NextOps Backend** | Frontend $\leftrightarrow$ Backend $\leftrightarrow$ Database | `http://54.56.21.23/devices` | JSON | JSON |
| **LLM Server** | Client $\leftrightarrow$ Ollama / vLLM $\leftrightarrow$ `.safetensors` | `http://54.56.21.23/api/generate` | JSON | JSON |

> [!IMPORTANT]
> **The Dual Truth of LLMs:**
> - **LLM is a file** (`.pkl` / `.safetensors` weights on disk).
> - **LLM is an API call** (JSON in $\rightarrow$ inference $\rightarrow$ JSON out, billed per **Input Tokens** + **Output Tokens**).

---

## 6. 🔌 What is an API Call & How to Make One? (Localhost Lab) 🧪

On your local machine (`localhost`), you can run both a traditional web server and an LLM server side by side:

- 🌐 **Traditional Web Server:** `localhost` running `nginx` on port `:80` serving `HTML, CSS, JS`.
- 🦙 **Local LLM Server:** `localhost` running `Ollama` on port `:11434` serving `Gemma 4 .safetensors`.

### Making the API Call (e.g., via Postman or `curl`) 📮
```text
[ Input: JSON ] ──> [ http://localhost:11434/api/generate ] ──> [ Output: JSON ]
```

Example request payload using **Postman** or `curl`:
```bash
curl http://localhost:11434/api/generate -d '{
  "model": "gemma4",
  "prompt": "Why is an LLM just an API call?"
}'
```

---

## 7. 💡 Mindset & Key Takeaways 🌟

> *"Nicha soch aur pao ka moch, kabhi aage badne nahi deta hai..."*  
> *(Small thinking and a sprained ankle never let you move forward—think big and build production-grade AI systems!)*

- [x] **Artifacts & Runtimes:** Just as React builds to `HTML/CSS/JS` for `nginx` and Java builds to `.war` for `Tomcat`, AI trains into `.pkl`/`.safetensors` for `Ollama`/`vLLM`.
- [x] **3 Hosting Requirements:** Compute (GPU) + Serving Runtime (`Ollama`/`vLLM`) + Model Artifact (`.safetensors`).
- [x] **LLM = API Call:** Clients interact with LLMs over HTTP REST endpoints (`/api/generate`) sending and receiving **JSON**.
- [x] **Token-Based Billing:** Cloud providers meter usage by counting **Input Tokens** and **Output Tokens**.
