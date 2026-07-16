# 💎 Ornativa Jewels – RAG Chatbot

A retrieval-augmented generation (RAG) chatbot built in **Flowise** that acts as a virtual jewellery sales assistant. It answers customer questions grounded strictly in a product catalogue, handles out-of-stock scenarios gracefully, and supports natural multi-turn conversations.

![Flowise](https://img.shields.io/badge/Flowise-Visual%20LLM%20Pipeline-1E90FF)
![OpenAI](https://img.shields.io/badge/LLM-gpt--4o--mini-412991)
![Vector Store](https://img.shields.io/badge/Vector%20Store-FAISS-orange)
![RAG](https://img.shields.io/badge/Architecture-RAG-brightgreen)

---

## 📖 Overview

**Ornativa Jewels** is a fictional jewellery brand based in Hyderabad, India. This project builds a chatbot that lets customers ask natural-language questions about the store's 10-product catalogue (rings, earrings, necklaces, bracelets) and get accurate, grounded answers — including price, material, weight, and stock availability — without hallucinating information that isn't in the catalogue.

The entire pipeline is built visually in **Flowise**, an open-source low-code tool for orchestrating LLM applications.

---

## 🏗️ Architecture

```
PDF File → Recursive Character Text Splitter → FAISS Vector Store ←→ OpenAI Embeddings
                                                       ↓
                                         Conversational Retrieval QA Chain
                                          ↑              ↑
                                     ChatOpenAI     Buffer Memory
                                                       ↓
                                               Chat Output
```

| Component | Choice | Why |
|---|---|---|
| **Document Loader** | PDF File | Loads the raw jewellery catalogue directly into the pipeline |
| **Text Splitter** | Recursive Character Text Splitter (500 chars, 50 overlap) | Keeps each product record intact within a single chunk |
| **Embeddings** | OpenAI `text-embedding-ada-002` | Strong semantic matching (e.g. "diamond jewellery" → "18K Gold + Diamond") |
| **Vector Store** | FAISS | Fast, lightweight, ideal for a small 10-product catalogue |
| **Chat Model** | `gpt-4o-mini` (temperature 0.3) | Cost-efficient, factual, low-hallucination responses |
| **Memory** | Buffer Memory | Enables follow-up questions like *"What is it made of?"* |
| **Chain** | Conversational Retrieval QA Chain (`stuff`) | Combines retrieved chunks + history + prompt into a grounded answer |

---

## 🎯 Prompt Design

```
You are Ornativa's virtual jewellery expert for Ornativa Jewels, Hyderabad, India.
Be polite, concise, and factual.
Answer customer questions using only the jewellery catalogue provided.
When listing products, include the name, price (in INR), material, and stock status.
If an item is out of stock, politely inform the customer and suggest a similar
available product from the catalogue.
If a question cannot be answered from the catalogue, say:
"I'm sorry, I don't have that information in our current catalogue.
Please visit our store or contact us for more details."
```

Key design decisions:
- Brand identity is baked into the persona for consistent tone
- Structured answers (price, material, stock) are enforced by instruction, not code
- Out-of-stock handling and fallback responses are prompt-driven to prevent hallucination

---

## 🚫 Out-of-Stock Handling

The bot doesn't hard-code stock logic — it's entirely retrieval-driven. When a customer asks about an unavailable item, the retrieved chunk surfaces the "Out of Stock" status, and the prompt instructs the model to suggest a similar available alternative:

| Out of Stock | Suggested Alternative |
|---|---|
| Ruby Solitaire Ring (R102) | Classic Diamond Ring (R101) |
| Emerald Cuff Bracelet (B402) | Gold Chain Bracelet (B401) |

---

## 💬 Sample Interaction

> **User:** What is the price of the Pearl Necklace?
>
> **Ornativa:** The Pearl Necklace (N201) is priced at ₹2,45,000. It is crafted in 18K Gold with Pearl, weighs 28.5 g, and is currently available. Would you like to know more or explore similar pieces?
>
> **User:** What is it made of?
>
> **Ornativa:** The Pearl Necklace (N201) is made of 18K Gold with Pearl — a beautiful combination of lustrous pearls set in elegant 18K gold, weighing 28.5 grams in total.

More sample queries — including diamond product listings, out-of-stock handling, and graceful refusals for off-topic questions — are documented in [`test_evidence.txt`](./test_evidence.txt).

---

## 🚀 Setup & Usage

1. **Import the chatflow**
   - Open Flowise → **Add New** → **Import**
   - Select [`Ornativa_Jewels_Chatbot.json`](./Ornativa_Jewels_Chatbot.json)

2. **Add your API key**
   - Go to **Credentials** → add a new **OpenAI API** credential
   - Set your API key and base URL (`https://api.openai.com/v1`, or your provider's endpoint)

3. **Upload the catalogue**
   - Click the **PDF File** node and upload [`Jewellery_Details.pdf`](./Jewellery_Details.pdf)

4. **Index the document**
   - Click **Upsert** and wait for confirmation

5. **Chat**
   - Click the **Chat** button and start asking about Ornativa Jewels products

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `Ornativa_Jewels_Chatbot.json` | Exportable Flowise chatflow (full pipeline) |
| `Jewellery_Details.pdf` | Product catalogue (10 items) used as the knowledge base |
| `test_evidence.txt` | 7 sample queries demonstrating retrieval, memory, and out-of-stock handling |

---

## 🛠️ Tech Stack

- **Flowise** – visual LLM orchestration
- **OpenAI** – embeddings (`text-embedding-ada-002`) and chat (`gpt-4o-mini`)
- **FAISS** – vector similarity search
- **RAG (Retrieval-Augmented Generation)** – grounding responses in source documents

---

## 📌 About

This project was built as a mini-project exploring RAG chatbot design — from document chunking strategy and vector search to prompt engineering for a grounded, brand-consistent conversational assistant.
