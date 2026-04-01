# 🤖 AI-Powered Customer Support & RAG Automation System

> An end-to-end intelligent automation system built with **n8n**, **Ollama**, and **Pinecone** that ingests knowledge documents from Google Drive and uses them to automatically respond to customer support emails via Gmail — with zero manual intervention.

---

## 📌 Project Overview

This project automates customer support for **Tech Haven** by combining a **Retrieval-Augmented Generation (RAG) pipeline** with an **AI email-response agent**. When a new policy or FAQ document is uploaded to Google Drive, it is automatically chunked, embedded, and stored in a Pinecone vector database. When a support email arrives in Gmail, an AI agent classifies it, retrieves relevant context from Pinecone, generates a human-friendly reply using a local LLM (Ollama), and sends the response — all without any human involvement.

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     RAG INGESTION PIPELINE                       │
│                                                                  │
│  Google Drive Folder  ──▶  Download File  ──▶  Text Splitter    │
│       (Trigger)                                      │           │
│                                             Default Data Loader  │
│                                                      │           │
│                                          Embeddings (Ollama)     │
│                                                      │           │
│                                        Pinecone Vector Store     │
│                                         (Insert, FAQ namespace)  │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                  CUSTOMER SUPPORT AGENT PIPELINE                 │
│                                                                  │
│  Gmail Trigger  ──▶  Text Classifier  ──▶  AI Agent             │
│                        (Ollama LLM)       (Ollama LLM)           │
│                              │                  │                │
│                       Customer Support    Pinecone Retrieval     │
│                              │            (retrieve-as-tool)     │
│                       Other ──▶  No-Op           │              │
│                                          Reply to Email (Gmail)  │
└──────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

- **Automatic Knowledge Ingestion** — Monitors a Google Drive folder; any new document is instantly chunked and embedded into Pinecone.
- **Intelligent Email Classification** — Incoming emails are classified as `Customer Support` or `Other` using a local LLM; non-support emails are silently ignored.
- **RAG-Powered Responses** — The AI agent retrieves semantically relevant content from the Pinecone vector store before composing replies, ensuring factual accuracy.
- **Fully Local LLM** — Uses Ollama (`qwen3-coder:480b-cloud` for chat, `nomic-embed-text` for embeddings) — no OpenAI API costs required.
- **Auto Reply via Gmail** — Generates and sends formatted email replies directly through Gmail OAuth2.
- **Namespace-Isolated Vector Store** — Documents are stored under the `FAQ` namespace in Pinecone for clean retrieval scoping.
- **Modular n8n Design** — Both workflows are independent and can be activated/deactivated separately.
- **Production-Active** — Both workflows are set to `active: true`, ready for live deployment.

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Workflow Orchestration | [n8n](https://n8n.io/) |
| Local LLM (Chat) | [Ollama](https://ollama.com/) — `qwen3-coder:480b-cloud` |
| Local Embeddings | [Ollama](https://ollama.com/) — `nomic-embed-text:latest` |
| Vector Database | [Pinecone](https://www.pinecone.io/) — Index: `demo2`, Namespace: `FAQ` |
| Document Storage | Google Drive |
| Email | Gmail (OAuth2) |
| AI Framework | n8n LangChain nodes (`@n8n/n8n-nodes-langchain`) |

---

## 📂 Workflow Explanation

### Workflow 1 — RAG Pipeline (`RAG_pipeline.json`)

This workflow is responsible for building and maintaining the knowledge base.

**Trigger:** Google Drive Trigger polls the `FAQ` folder every minute for new files.

**Steps:**
1. **Google Drive Trigger** — Detects when a new file is created in the watched folder.
2. **Download File** — Downloads the file binary from Google Drive using its file ID.
3. **Default Data Loader** — Loads the binary file content for processing; operates in binary mode with custom text splitting.
4. **Recursive Character Text Splitter** — Splits the document into manageable, overlapping chunks for embedding.
5. **Embeddings Ollama** — Converts each text chunk into a vector using `nomic-embed-text:latest`.
6. **Pinecone Vector Store (Insert)** — Stores the embeddings in the `demo2` Pinecone index under the `FAQ` namespace.

**Query Path (Chat):**
7. **When Chat Message Received** — Chat trigger activates the retrieval agent.
8. **Ollama Chat Model** — Powers the AI agent with `qwen3-coder:480b-cloud`.
9. **Pinecone Vector Store (Retrieve-as-Tool)** — Exposes the FAQ vector store as a tool the agent can call.
10. **AI Agent** — Answers questions by retrieving context from Pinecone and generating a response.

---

### Workflow 2 — Customer Support (`Customer_Support.json`)

This workflow handles the end-to-end automated email response cycle.

**Trigger:** Gmail Trigger polls the inbox every minute for new emails.

**Steps:**
1. **Gmail Trigger** — Polls Gmail inbox; retrieves full email content including plain text body.
2. **Text Classifier** — Uses `qwen3-coder:480b-cloud` (via Ollama) to classify the email as `Customer Support` or `Other`.
3. **Branch A — Customer Support:**
   - **AI Agent** — Receives the email text; queries Pinecone for relevant policy/FAQ data using the `knowledgeBase` tool; composes a professional, emoji-friendly reply signed as *Mr. Virus*.
   - **Ollama Chat Model1** — Provides the LLM backbone for the AI Agent.
   - **Pinecone Vector Store (Retrieve-as-Tool)** — Retrieves FAQ and policy data from the `demo2` index.
   - **Embeddings Ollama** — Generates query embeddings for semantic search against Pinecone.
   - **Reply to a Message** — Sends the AI-generated reply back to the original email thread via Gmail.
4. **Branch B — Other:** Emails routed here hit a **No Operation** node and are silently dropped.

---

## 🌐 Real-World Use Cases

- **E-commerce Support Desk** — Auto-answer questions about return policies, shipping times, and product details.
- **SaaS Onboarding** — Respond to trial user questions using your docs as the knowledge base.
- **Internal IT Helpdesk** — Classify and answer IT tickets using internal policy documents.
- **Healthcare Clinic** — Answer appointment, billing, and policy FAQs automatically.
- **Educational Institution** — Handle student admission and fee-related queries from a document base.

---

## 🚀 Future Improvements

- Add memory/conversation history to the AI Agent for multi-turn email threads.
- Integrate Slack or Teams notification for emails that couldn't be answered confidently.
- Add a human-in-the-loop approval step before sending replies for sensitive queries.
- Support multi-format ingestion (PDFs, spreadsheets, web pages) in the RAG pipeline.
- Implement confidence scoring; escalate low-confidence responses to a human agent.
- Add email sentiment analysis to prioritize urgent or frustrated customers.
- Migrate from Ollama to a cloud LLM (OpenAI/Claude) for higher throughput environments.

---

## ⚙️ Setup Guide

### Prerequisites

- n8n instance (self-hosted or cloud — [n8n.io](https://n8n.io/))
- Ollama installed locally with models pulled:
  ```bash
  ollama pull nomic-embed-text
  ollama pull qwen3-coder:480b-cloud
  ```
- Pinecone account with an index named `demo2`
- Google account with Drive and Gmail access
- n8n Google OAuth2 credentials configured

---

### Step 1 — Import Workflows into n8n

1. Open your n8n instance.
2. Go to **Workflows → Import from File**.
3. Import `RAG_pipeline.json` first, then `Customer_Support.json`.
4. Both workflows will appear in your workflow list as inactive.

---

### Step 2 — Configure Google Drive Credentials

1. In n8n, go to **Credentials → New → Google Drive OAuth2 API**.
2. Create a Google Cloud project at [console.cloud.google.com](https://console.cloud.google.com).
3. Enable the **Google Drive API** and **Gmail API**.
4. Create OAuth2 credentials (Web Application type).
5. Add your n8n instance URL as an authorized redirect URI: `https://your-n8n-domain/rest/oauth2-credential/callback`
6. Copy **Client ID** and **Client Secret** into n8n.
7. Click **Connect** and authorize with your Google account.
8. In the **RAG Pipeline** workflow, open the `Google Drive Trigger` node and update `folderToWatch` to your own Google Drive folder ID (visible in the folder's URL).

---

### Step 3 — Configure Gmail Credentials

1. In n8n, go to **Credentials → New → Gmail OAuth2 API**.
2. Use the same Google Cloud project and OAuth2 credentials from Step 2.
3. Ensure the **Gmail API** is enabled.
4. Click **Connect** and authorize with the Gmail account you want to monitor.
5. In the **Customer Support** workflow, the `Gmail Trigger` and `Reply to a message` nodes will automatically use this credential.

---

### Step 4 — Configure Pinecone

1. Sign up at [pinecone.io](https://www.pinecone.io/) and create a new index:
   - **Index Name:** `demo2`
   - **Dimensions:** `768` (matches `nomic-embed-text` output)
   - **Metric:** `cosine`
2. Copy your **Pinecone API Key** from the dashboard.
3. In n8n, go to **Credentials → New → Pinecone API**.
4. Paste your API key and save.
5. All Pinecone nodes in both workflows will use this credential.

---

### Step 5 — Configure Ollama

1. Ensure Ollama is running: `ollama serve`
2. In n8n, go to **Credentials → New → Ollama API**.
3. Set the **Base URL** to your Ollama server (default: `http://localhost:11434`).
   > If n8n is running in Docker, use `http://host.docker.internal:11434` instead of `localhost`.
4. Save the credential.
5. All Ollama nodes in both workflows reference this credential.

---

### Step 6 — Activate Workflows

1. Open each workflow.
2. Click the **Active** toggle in the top-right corner.
3. Upload a test `.docx` FAQ document to your Google Drive folder to trigger the RAG pipeline.
4. Send a test email to your monitored Gmail inbox to trigger the Customer Support pipeline.

---

## 🔄 Replacing Ollama with OpenAI

Prefer using OpenAI GPT models instead of a local Ollama instance? Follow these steps:

### Step A — Get Your OpenAI API Key

1. Go to [platform.openai.com](https://platform.openai.com).
2. Navigate to **API Keys → Create new secret key**.
3. Copy the key immediately (it is shown only once).

### Step B — Add OpenAI Credentials in n8n

1. In n8n, go to **Credentials → New → OpenAI API**.
2. Paste your API key and save as `OpenAI account`.

### Step C — Replace Chat Model Nodes

For every node of type **Ollama Chat Model** (`lmChatOllama`) in both workflows:

1. **Delete** the Ollama Chat Model node.
2. **Add** a new node: search for `OpenAI Chat Model` (`@n8n/n8n-nodes-langchain.lmChatOpenAi`).
3. Set the model to `gpt-4o` or `gpt-4o-mini`.
4. Select your `OpenAI account` credential.
5. **Reconnect** the new node to the same AI Agent or Text Classifier it was previously connected to (the connection type is `ai_languageModel`).

### Step D — Replace Embedding Nodes

For every node of type **Embeddings Ollama** (`embeddingsOllama`):

1. **Delete** the Ollama Embeddings node.
2. **Add** a new node: search for `Embeddings OpenAI` (`@n8n/n8n-nodes-langchain.embeddingsOpenAi`).
3. Set the model to `text-embedding-3-small` (dimensions: 1536).
4. Select your `OpenAI account` credential.
5. **Reconnect** to the Pinecone Vector Store node (connection type: `ai_embedding`).

> ⚠️ **Important:** If you switch to OpenAI embeddings, you must re-create your Pinecone index with **1536 dimensions** (instead of 768 used by `nomic-embed-text`) and re-ingest all documents.

### Step E — Update Pinecone Index (if switching embeddings)

1. Delete your existing `demo2` index in Pinecone.
2. Create a new index with the same name but **1536 dimensions**.
3. Re-upload your FAQ documents to Google Drive to trigger re-ingestion.

---

## 📄 Sample Knowledge Base Document

A ready-to-use sample FAQ and policy document for **Tech Haven** is included in this repository: `Policy_and_FAQ_Document.docx`.

This file covers everything the AI agent needs to answer customer emails out of the box:

| Section | Contents |
|---------|----------|
| Shipping Policy | Processing time, shipping speeds, costs, international shipping, tracking |
| Return & Refund Policy | 30-day return window, conditions, refund processing time, exclusions |
| Warranty Policy | 1-year manufacturer warranty, claims process, exclusions |
| Payment Policy | Accepted methods (Card, PayPal, Apple Pay, Google Pay, BNPL), currency |
| Privacy Policy | Data collection, protection, cookies |
| Contact Information | Email, phone, live chat, business hours |
| FAQs | Order tracking, cancellations, price matching, damaged items, bulk discounts, gift cards |

**How to use it:**
1. Upload `Policy_and_FAQ_Document.docx` to your watched Google Drive `FAQ` folder.
2. The RAG pipeline will automatically detect, chunk, embed, and index it into Pinecone.
3. The Customer Support agent will immediately be able to answer emails based on its contents.

You can replace or extend this document with your own business policies at any time — just upload the new file to the same folder and it will be indexed automatically.

---

## 📁 Project Structure

```
├── RAG_pipeline.json              # n8n workflow: document ingestion + RAG chat
├── Customer_Support.json          # n8n workflow: Gmail classifier + auto-reply agent
├── Policy_and_FAQ_Document.docx   # Sample knowledge base for Tech Haven
└── README.md                      # This file
```

---

## 📄 License

This project is open for personal and commercial use. Attribution appreciated but not required.
