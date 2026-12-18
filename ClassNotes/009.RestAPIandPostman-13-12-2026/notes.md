# 009. 📮 REST APIs & Postman: Architecture, Endpoints & Microservices 🛠️

**Date:** December 13, 2026 📅  
**Session:** 009 🎓  
**Batch:** Agentic AI & Forward Deployed Engineering (FDE) – Batch 1 🏆  
**Source Reference:** [`diagram.pdf`](file:///c:/DevOpsInsiders/AgenticAIBatch1/agentic-ai-fde-batch-1/ClassNotes/009.RestAPIandPostman-13-12-2026/diagram.pdf) 📊  

---

## 1. 🔌 What is an API? (The Communication Medium) 🤝

> *"API 2 application ke bich communication ka sadhan hai.."*  
> *(An API is the medium of communication between two software applications.)*

```mermaid
flowchart LR
    App1["🛒 Application 1<br/><b>Amazon</b>"] <-->|"API Request & Response<br/>('De naa pliz..' ↔ 'Ami tumako khub bhalo bhashi')"| App2["💳 Application 2<br/><b>Razorpay</b>"]
```

For example, when you check out on **Amazon**, Amazon does not process bank cards itself—it calls **Razorpay's API** to initiate and verify the payment.

---

## 2. 🗂️ API Taxonomy: Architecture & Access Levels 🌐

APIs can be categorized along two main dimensions: **how they are built (Architecture)** and **who can call them (Access)**.

```mermaid
flowchart TD
    API["🔌 API"]
    API --> ARCH["🏛️ By Architecture"]
    API --> ACC["🔐 By Access"]
    
    ARCH --> REST["🌐 REST API"]
    ARCH --> SOAP["🧼 SOAP API"]
    ARCH --> GQL["◈ GraphQL API"]
    ARCH --> GRPC["⚡ gRPC"]
    
    ACC --> PUB["🌍 Public API"]
    ACC --> PRI["🔒 Private API"]
    ACC --> B2B["🤝 Partners API (B2B)"]
```

| Dimension | Types | Description |
| :--- | :--- | :--- |
| **Architecture** | `REST API`, `SOAP API`, `GraphQL API`, `gRPC` | Defines the protocol, payload format, and communication contract. |
| **Access** | `Public API`, `Private API`, `Partners API (B2B)` | Defines visibility: open to everyone, internal-only, or shared with business partners. |

---

## 3. 🌐 REST API & Its 4 Core Components 🧱

**REST (Representational State Transfer):**  
*"REST ek architectural style hai. HTTP ke madhyam se expose karta hai.."*

Every REST API call is built from **4 essential components** (*"REST API me 4 component hota hai"*):

```mermaid
flowchart TD
    REST["🌐 REST API Request"]
    REST --> EP["1️⃣ Endpoint (URL)<br/><i>http://56.54.21.12/api/v1/...</i>"]
    REST --> MT["2️⃣ Method<br/><i>GET | POST | PUT | DELETE</i>"]
    REST --> HD["3️⃣ Header<br/><i>key: value pairs</i>"]
    REST --> BD["4️⃣ Body<br/><i>JSON Payload</i>"]
```

### Example Cinema Platform Endpoints:
- `http://56.54.21.12/api/v1/movies`
- `http://56.54.21.12/api/v1/booking`
- `http://56.54.21.12/api/v1/payment`
- `http://56.54.21.12/api/v1/wallet`

| Component | Details | Examples |
| :--- | :--- | :--- |
| **1. Endpoint (URL)** | Target server address + API version + resource path | `http://56.54.21.12/api/v1/movies` |
| **2. Method** | HTTP action verb | `GET`, `POST`, `PUT`, `DELETE` |
| **3. Header** | Metadata in `key: value` pairs | `Content-Type: application/json`, `Authorization: token` |
| **4. Body** | Structured data payload sent in the request | `JSON` |

---

## 4. 🧰 Tools to Call REST APIs & The 6-Step Lab Plan 🚀

### 4.1 Ways to Invoke an API
- **GUI:** **Postman**
- **CLI:** `curl`
- **Code / SDKs:** `Python`, `Java`, `Go`, `JavaScript (JS)`

> [!TIP]
> **Postman — *"Hatiyar to call API"*** 🗡️  
> Postman is an API development and testing tool where you can pass the **URL**, **Header**, **Type (Method)**, and **Body** to inspect live requests and responses.

### 4.2 The 6-Step Hands-On Roadmap 📋
1. 🔍 Explore REST APIs.
2. ⬇️ Install Postman.
3. ⚙️ Setup Postman.
4. 🌊 *"Request, Response ko feel karenge.."*
5. 💃 *"Data ke saath dance karenge.."*
6. 📊 *"Data ko consume karke ek dashboard bana denge.."*

---

## 5. 🐶 Live Public API Anatomy: `https://dog.ceo` 🌐

A public API like **Dog CEO** (`https://dog.ceo` $\rightarrow$ server IP `87.56.54.23` running backend in `Python, Java, Go, Rust, .NET` + `Database`) exposes multiple resource paths under a single domain:

```mermaid
flowchart LR
    Client["👥 Clients"] -->|REST API| Domain["🌐 Domain: https://dog.ceo<br/><i>(87.56.54.23)</i>"]
    Domain --> P1["/api/breeds/image/random<br/><i>Get random dog</i>"]
    Domain --> P2["/api/breeds/list/all<br/><i>List all breeds</i>"]
    Domain --> P3["/api/breed/hound/images<br/><i>Images by breed</i>"]
    Domain --> P4["/api/breed/hound/list<br/><i>Get sub-breeds</i>"]
```

Every endpoint call specifies its **Request Type (Method)**, **Request Header**, and **Request Body**.

---

## 6. 🎬 Microservices Case Study: `neelamcinema` 🍿

In production enterprise systems, a single frontend talks to multiple independent backend microservices over REST APIs:

```mermaid
flowchart LR
    FE["🖥️ neelamcinema-frontend"] --> S1["🎟️ neelamcinema-booking-service"]
    FE --> S2["🔐 neelamcinema-auth-service"]
    FE --> S3["💳 neelamcinema-wallet-service"]
    FE --> S4["🎬 neelamcinema-catalog-service"]
    
    S1 --> DB[("🐘 Database")]
    S2 --> DB
    S3 --> DB
    S4 --> DB
```

---

## 7. 🏆 The Forward Deployed Engineer Formula 💡

> [!IMPORTANT]
> $$\mathbf{L1 + L2 = FDE}$$
> Combining **L1** (Infrastructure, Linux, Cloud, Deployment) with **L2** (APIs, Microservices, Python, LLMs & Agentic AI) is what creates a **Forward Deployed Engineer (FDE)**.
