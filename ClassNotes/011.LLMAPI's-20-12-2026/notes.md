# 011. ⚡ LLM REST APIs: Ollama, Groq, Weights & Local Inference 🦙

**Date:** December 20, 2026 📅  
**Session:** 011 🎓  
**Batch:** Agentic AI & Forward Deployed Engineering (FDE) – Batch 1 🏆  
**Source Reference:** [`diagram.pdf`](file:///c:/DevOpsInsiders/AgenticAIBatch1/agentic-ai-fde-batch-1/ClassNotes/011.LLMAPI's-20-12-2026/diagram.pdf) 📊  

---

## 1. 📋 Session Agenda 🎯

1. **GitHub REST API Revision** (`Repository Delete`, `Repository Create`, `Users Details Get`)
2. **Ollama REST APIs** (Running & calling local LLMs via Postman)
3. **Groq REST APIs** (Cloud inference homework & API key setup)

---

## 2. 🐙 GitHub REST API Revision 🔄

Every GitHub operation maps cleanly to the 4 REST API pillars (**Endpoint**, **Headers**, **Method**, **Body**):

| Operation | Endpoint | Method | Headers | Body |
| :--- | :--- | :---: | :--- | :--- |
| **Repository Delete** | `https://api.github.com/repos/OWNER/REPO` | `DELETE` | `Accept: application/vnd.github+json` *(recommended)*<br/>`Authorization: Bearer <token>` | None |
| **Repository Create** | `https://api.github.com/user/repos` | `POST` | `Accept: application/vnd.github+json`<br/>`Authorization: Bearer <token>` | JSON (`name`, `description`, `private`) |
| **Users Details Get** | `https://api.github.com/user` | `GET` | `Accept: application/vnd.github+json`<br/>`Authorization: Bearer <token>` | None |

---

## 3. 🦙 Ollama REST API: Calling Local LLMs Like Any Backend Service 🌐

Whether you call **GitHub's REST API** (`https://api.github.com/`) or **Ollama / vLLM** on your local machine (`http://localhost:11434`), the client-server interaction pattern is identical:

```mermaid
flowchart LR
    subgraph Cloud["GitHub Cloud API"]
        C1["📮 Postman / Client"] -->|"Endpoint + Header +<br/>Method + Body"| G["🐙 GitHub REST API<br/><i>https://api.github.com/ (56.54.54.23)<br/>Python, Go, Java, .NET</i>"] --> DB[("🗄️ GitHub Database")]
    end
    subgraph Local["Local LLM Server (localhost:11434)"]
        C2["📮 Postman / Client"] -->|"POST /api/generate"| O["🦙 ollama / vllm<br/><i>http://localhost:11434</i>"]
        O --> M1["💾 gemma 4b.safetensors"]
        O --> M2["💾 deepseek"]
    end
```

### 3.1 Calling Ollama via Postman 📮
| Component | Value |
| :--- | :--- |
| **Endpoint** | `http://localhost:11434/api/generate` (`http://localhost:11434` + `/api/generate`) |
| **Method** | `POST` |
| **Headers** | None *(or `Content-Type: application/json`)* |
| **Body (JSON)** | ```json<br>{<br>  "model": "gemma",<br>  "prompt": "Hi Mohan, How Are you?"<br>}<br>``` |

---

## 4. 🛠️ Step-by-Step Lab: Running Ollama Locally & Hitting It with Postman 💻

> *"Local pr ollama dalke isko postman se hit karke response get karna hai."*

1. **Install & Run Ollama:** Start Ollama on your local machine and pull/load a model (`gemma`, `mistral`, `deepseek`).
   - **Windows PowerShell Single Command:**
     ```powershell
     irm https://ollama.com/install.ps1 | iex
     ```
2. **Hardware Requirement:** *"Chotu model ke lie 8 GB RAM, chota GPU."* (Lightweight models require ~8 GB RAM and a modest GPU).
3. **Explore Ollama REST API Docs:** Check the endpoint paths and request schema (`/api/generate`, `/api/chat`).
4. **Configure Postman:** Fill in **Endpoint** (`http://localhost:11434/api/generate`), **Method** (`POST`), **Headers**, and **JSON Body** with your target `model` and `prompt`.

---

## 5. ⚖️ Core Concept: What Are Model Weights? 🧠

> [!IMPORTANT]
> **"Har model ka ek weight hota hai..."**  
> **Model Weight:** Trained numerical parameters in which all the patterns learned by the model during training are encoded.

- During **training**, the algorithm adjusts these weights based on massive datasets.
- During **inference**, a runtime like **Ollama** or **vLLM** loads these weight files (e.g., `gemma 4b.safetensors`) into memory/GPU to compute predictions for your prompt.

---

## 6. 📝 Homework: Groq REST API ⚡

- [ ] Create an account on **Groq** (`console.groq.com`).
- [ ] Generate a **Groq API Key**.
- [ ] Read the **Groq API documentation** to find the exact **Endpoint**, **Headers** (`Authorization: Bearer <API_KEY>`), **Method** (`POST`), and **JSON Body**.
- [ ] Call a Groq-hosted LLM from **Postman** and inspect the JSON response.

---

## 7. 🎤 Interview Questions to Prepare 💡

1. **What is Ollama?**
2. **What is Model Inference?**
3. **What is Model Weight?**
4. **What is the difference between an LLM and Ollama?**
5. **What is a REST API?**
6. **Which port does Ollama use?** *(Default: `11434`)*
7. **Write a clean JSON request body for an LLM API call.**
8. **What is Streaming?**
9. **How will you connect a local LLM with Postman?**

---

## 8. 📢 Cohort Announcement: L1 Operations Automator (Fast Track 4-Month Cohort) 🚀

- **Start Date:** **18th January 2027**
- **Format:** **Daily Two Shows (Same Topic)** — *100% Live, No Recordings!*
  - ☀️ **Afternoon Show:** `1:00 PM to 3:30 PM` (2.5 Hours) — *For Night Shift folks*
  - 🌙 **Night Show:** `9:00 PM to 11:30 PM` (2.5 Hours) — *For Day Shift folks*
- **Rule:** *"Ek din me dono me se koi bhi class karli to kaam done... ABSE NO EXCUSE, NO BAHANA, KAISE BHI KARNA HAI BS..."*
