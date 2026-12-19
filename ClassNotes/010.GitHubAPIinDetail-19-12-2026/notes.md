# 010. 🐙 GitHub REST API in Detail: JSON, Endpoints & Postman Lab 🛠️

**Date:** December 19, 2026 📅  
**Session:** 010 🎓  
**Batch:** Agentic AI & Forward Deployed Engineering (FDE) – Batch 1 🏆  
**Source Reference:** [`diagram.pdf`](file:///c:/DevOpsInsiders/AgenticAIBatch1/agentic-ai-fde-batch-1/ClassNotes/010.GitHubAPIinDetail-19-12-2026/diagram.pdf) 📊  

---

## 1. 🎯 Why REST APIs & JSON Matter for Agentic AI 🤖

> *"REST pr isliye ghuse kyuki jitne bhi LLM hai vo sab API call hai."*  
> *"LLM ek file hai jo kisi server pr, ya container me deployed hoga... ollama ya vllm ke upar.."*

Every LLM and AI tool is ultimately exposed over a REST API that accepts and returns **JSON**. Mastering REST APIs and JSON structures is mandatory before building AI Agents that call external tools and services.

---

## 2. 🌐 Where Do Endpoints Come From? (*"Endpoint Kaha Se Lana Hai"*) 📡

```mermaid
flowchart TD
    EP["🌐 API Endpoints"]
    EP --> TP["☁️ Third-Party Endpoints"]
    EP --> SH["🐳 Self-Hosted Endpoints"]
    
    TP --> D["🐶 Dogs API"]
    TP --> N["🚀 NASA API"]
    TP --> G["🐙 GitHub REST API"]
    TP --> O["🦙 Ollama REST API"]
    TP --> Q["⚡ Groq REST API"]
    
    SH --> RC["🎬 Regal Cinema<br/><i>Deploy containers in a VM using Docker</i>"]
```

| Category | Examples | Use Case |
| :--- | :--- | :--- |
| **Third-Party Endpoints** | Dogs API, NASA API, GitHub REST API, Ollama REST API, Groq REST API | Ready-to-use APIs provided by external platforms or local inference runtimes. |
| **Self-Hosted Endpoints** | **Regal Cinema** (containers deployed on a VM with Docker) | Custom microservices you build, containerize, and expose yourself. |

---

## 3. 🔄 REST API Recap & Real-World Examples 📬

Every REST call uses **4 components**: **Endpoint**, **HTTP Method** (`GET`, `POST`, `PUT`, `DELETE`), **HTTP Header**, and **Body**.

### Testing APIs with Postman:
- **NASA API (`GET`):** Fetch space & astronomy data directly from NASA's database.
- **Dogs API (`PUT`):** *"New breed add karni hai"* $\rightarrow$ Send a `PUT` request with a JSON body representing the new breed to the Dogs API.

---

## 4. 📄 JSON in Detail: Terraform Map vs. JSON 🧱

> *"JSON data ko rakhne ka ek tarika hai.."*  
> *(JSON is a standardized way to structure and store key-value data.)*

### 4.1 Key Rules of JSON
- **Key** is **always a string** (wrapped in double quotes `"key"`).
- **Value** can be **anything**: string, number, boolean, array, or a nested JSON object.

### 4.2 Side-by-Side Comparison: Terraform Map vs. JSON

| Terraform Map (HCL) | JSON |
| :--- | :--- |
| ```hcl<br>{<br>  key1 = value1<br>  key2 = value2<br>}<br>``` | ```json<br>{<br>  "key1": "value1",<br>  "key2": "value2"<br>}<br>``` |
| ```hcl<br>{<br>  rg1 = "eastus"<br>  rg2 = "westus"<br>}<br>``` | ```json<br>{<br>  "rg1": "eastus",<br>  "rg2": "westus"<br>}<br>``` |

### 4.3 Nested JSON Object Example
```json
{
  "rg1": {
    "name": "rg-dhondhu"
  },
  "rg2": {
    "name": "rg-dhondhu"
  }
}
```

---

## 5. 🐙 GitHub REST API Deep Dive: Create a Repository via Postman 🚀

**Target:** Create a new GitHub repository directly using the **GitHub REST API** instead of clicking through the GitHub web UI.

```mermaid
flowchart LR
    UI["🌐 GitHub Frontend"] -.->|"Bypass UI"| API
    PM["📮 Postman<br/><i>Endpoint + Method +<br/>Headers + JSON Body</i>"] -->|"POST /user/repos"| API["🐙 GitHub REST API"]
    API --> DB[("🗄️ GitHub Database<br/><i>Repository Details</i>")]
```

### 5.1 Request Configuration in Postman ⚙️

| Component | Value |
| :--- | :--- |
| **Endpoint** | `https://api.github.com/user/repos` |
| **Method** | `POST` |
| **Headers** | `Accept: application/vnd.github+json` *(recommended)*<br/>`Authorization: Bearer <token>` |

### 5.2 Body Parameters (*"BODY hmesha JSON format me banegi.."*)
| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `name` | `string` | **Yes** | The name of the repository. |
| `description` | `string` | No | A short description of the repository. |
| `homepage` | `string` | No | A URL with more information about the repository. |
| `private` | `boolean` | No | Whether the repository is private (Default: `false`). |

#### Example Request Body (`JSON`):
```json
{
  "name": "lemon-repo",
  "description": "This is a lemon repo",
  "private": false
}
```

---

## 6. 📝 Homework & Action Items 🎯

- [ ] **Task 1:** Create a **new branch** in a GitHub repository using the GitHub REST API (via Postman).
- [ ] **Task 2:** **Delete** a GitHub repository using the GitHub REST API (via Postman).
