# 008. 🌐 REST APIs: Client-Server Architecture, HTTP & JSON 🔌

**Date:** December 12, 2026 📅  
**Session:** 008 🎓  
**Batch:** Agentic AI & Forward Deployed Engineering (FDE) – Batch 1 🏆  
**Source Reference:** [`diagram.pdf`](file:///c:/DevOpsInsiders/AgenticAIBatch1/agentic-ai-fde-batch-1/ClassNotes/008.RESTAPI-12-12-2026/diagram.pdf) 📊  

---

## 1. 🧭 Where REST APIs Fit in the Agentic AI Stack 🧩

Every modern AI system connects user-facing interfaces, backend services, databases, and the **Agentic AI Layer** over standardized APIs:

```mermaid
flowchart LR
    UI["🖥️ Frontend (Ek Interface)<br/><i>Chat, Web, Mobile, Audio</i>"] <-->|REST API| BE["⚙️ Backend / REST API"]
    BE <--> DB[("🗄️ Database")]
    UI <--> Agent["🤖 Agentic AI Layer"]
    Agent --> LLM["🧠 LLM<br/><i>(LLM is a file)</i>"]
    Agent --> Tools["🛠️ Tools<br/><i>(To perform tasks)</i>"]
    Agent --> MCP["🔌 MCP"]
    Agent --> RAG["📚 RAG"]
```

### Core Questions Covered in This Session ❓
1. **What is an API?**
2. **What is a REST API?**
3. **What are Client and Server?**
4. **What is JSON?**
5. **What are Headers, Body, and Method?**

---

## 2. 🧠 Recap: LLM is a File & a REST API Call 📁

- **Model:** A file containing a learned mathematical formula.
- **Large Language Model (LLM):** A file containing millions/billions of tokens and mathematical weights.
- **Hosting Parallel:** Just like Frontend source code builds into `HTML/CSS/JS` artifacts served by **nginx** on port `80` (`56.54.56.21`), an LLM artifact (`dhondhu_llm.safetensors`) is served by **Ollama (`11434`) / vLLM** on a server (`54.56.21.23:11434`).

```mermaid
flowchart LR
    subgraph Web["Web Hosting"]
        SC["📝 Source Code"] -->|build| ART["📦 Artifacts<br/><i>HTML, CSS, JS</i>"] --> NGX["🟩 nginx (80)<br/>56.54.56.21"]
    end
    subgraph AI["LLM Hosting"]
        LLM["💾 dhondhu_llm.safetensors"] --> OLL["🦙 ollama (11434) / vllm<br/>54.56.21.23:11434"]
    end
```

> [!IMPORTANT]
> **"LLM is a REST API call."**  
> To interact with an LLM—whether local or cloud-hosted—your application simply makes an HTTP REST API call to its endpoint (e.g., `54.56.21.23:11434`).

---

## 3. 🔌 What is an API & REST API? 📡

- **API (Application Programming Interface):**  
  *"Do application ke bich communication ka madhyam"* — the standardized communication medium that allows two separate software applications to talk to each other.
- **REST API (Representational State Transfer):**  
  The universal architectural style (*"Common Tarika"*) for building web APIs over HTTP.

### 3.1 Client vs. Server in 3-Tier Architecture 🖥️
- **Client (Frontend):** The application initiating the request (e.g., React, Next.js, Angular compiled into `HTML, CSS, JS` at `56.54.54.56`).
- **Server (Backend):** The application processing logic and querying data (e.g., Python, Java, .NET at `56.54.56.54`) backed by a database (e.g., **PostgreSQL**).

### 3.2 Cross-Language Communication Example 🔄
Because REST APIs use standard HTTP and text-based data formats (**JSON**, XML, YAML), a **Python Client** can seamlessly talk to a **Java Server**:

```mermaid
sequenceDiagram
    participant C as 🐍 Python Client
    participant S as ☕ Java Server (54.56.54.21:8080)
    participant D as 🐘 Postgres DB

    C->>S: HTTP Request ("I need students data")
    S->>D: Query Students Data
    D-->>S: Return Rows
    S-->>C: HTTP Response ("Le student data" in JSON)
```

### 3.3 Data Interchange Formats 📄
- **JSON** *(JavaScript Object Notation)* — Primary standard for REST APIs & LLMs
- **XML** — Legacy enterprise format
- **YAML** — Common for configuration & DevOps manifests

---

## 4. 🧱 The 4 Pillars of a REST API Request & Response 📬

> [!TIP]
> **"Ye charo chize ratt dalo..."** — Master these four components of every HTTP Request:

```mermaid
flowchart TD
    REQ["📨 HTTP Request"]
    REQ --> EP["1️⃣ HTTP Endpoint<br/><i>e.g., 54.56.54.21:8080</i>"]
    REQ --> MET["2️⃣ HTTP Method<br/><i>GET, POST, PUT, DELETE</i>"]
    REQ --> HDR["3️⃣ HTTP Headers<br/><i>key: value (Content-Type, Authorization)</i>"]
    REQ --> BOD["4️⃣ Request Body<br/><i>JSON Payload (e.g., 'I need students data')</i>"]
```

### 4.1 Request Breakdown 📤
| Component | Description | Example |
| :--- | :--- | :--- |
| **1. HTTP Endpoint** | Network address (`IP:Port` or URL + path) of the server | `http://54.56.54.21:8080` or `http://54.56.21.23:11434` |
| **2. HTTP Method** | Operation verb specifying the action to perform | `GET` (Read), `POST` (Create/Infer), `PUT` (Update), `DELETE` (Remove) |
| **3. HTTP Headers** | Metadata sent as `key: value` pairs | `Content-Type: application/json`<br/>`Authorization: Bearer <Token>` |
| **4. Request Body** | Actual data payload sent to the server | `{"query": "I need students data"}` |

### 4.2 Response Breakdown 📥
When the server finishes processing, it returns an **HTTP Response** composed of:
1. **HTTP Response Codes:** Numeric status indicating outcome (e.g., `200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`, `500 Internal Server Error`).
2. **HTTP Headers:** `key: value` metadata (e.g., `Content-Type: application/json`).
3. **Response Body:** The requested data or generated output (e.g., `Students Data` in JSON).

---

## 5. 📝 Homework & Action Items 🛠️

- [ ] **Install Postman:** Download and install **Postman** on your machine to practice sending `GET` and `POST` REST API requests with custom headers and JSON bodies.
- [ ] **Memorize the 4 Request Pillars:** Endpoint, Method, Headers, and Body.
