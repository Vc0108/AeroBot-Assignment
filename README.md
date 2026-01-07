# ✈️ AeroBot: Aviation Retrieval-Augmented Generation (RAG) System

AeroBot is an intelligent assistant designed to query and retrieve information from aviation-specific datasets. By combining **Retrieval-Augmented Generation (RAG)** with structured database lookups, this project provides accurate, context-aware answers regarding flight policies and aviation data.

---

## 🚀 Overview
This project bridges the gap between static aviation documents and LLMs. It allows users to ask natural language questions about flight regulations and policies, fetching real-time data from both PDF documents and a SQL database.

## 📂 Project Structure
- **`app/`**: Core application logic and UI components.
- **`db/`**: Data storage and management scripts.
- **`aviation.db`**: SQLite database containing structured aviation records.
- **`flight_policy.pdf`**: Source document for unstructured knowledge retrieval.
- **`test_rag.py`**: Evaluation script for testing the RAG pipeline's accuracy.
- **`generate_pdf.py`**: Utility script for processing or generating aviation documentation.
- **`.env`**: Configuration for API keys and environment variables.

## 🛠️ Tech Stack
- **Language:** Python
- **RAG Framework:** (e.g., LangChain / LlamaIndex)
- **Database:** SQLite
- **Environment:** Streamlit / Flask
- **Data Processing:** PyPDF2 / PDFPlumber

## 🌟 Key Features
- **Hybrid Search:** Queries both unstructured PDF text and structured SQL data.
- **Context-Aware Responses:** Uses RAG to ensure the LLM provides grounded answers based *only* on the provided flight policies.
- **Policy Analysis:** Extracts complex information from `flight_policy.pdf` instantly.

## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Vc0108/Your-Repo-Name.git](https://github.com/Vc0108/Your-Repo-Name.git)
   cd Your-Repo-Name
