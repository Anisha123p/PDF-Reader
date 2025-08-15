# PDF-Reader

A streamlined Python tool to *read PDF documents*, identify their content, and provide AI-powered summarization and answers using Google’s Generative AI. Built with Streamlit for ease of use, and backed by FAISS for fast embedding-based document retrieval.

---

##  Features

- *PDF Upload & Processing*: Drop in a PDF document and chunk its contents for embedding.
- *Semantic Search / Q&A*: Ask questions based on content; using vector embeddings and similarity search powered by FAISS for fast, accurate retrieval.
- *Generative AI Response*: Uses Google’s Gemini models to craft informed responses from retrieved content.
- *User-Friendly Web UI*: Simple Streamlit interface for intuitive interaction.

---

##  Prerequisites

| Requirement                 | Details                                   |
|----------------------------|-------------------------------------------|
| Python                     | >=3.10, <=3.11 (recommended)           |
| Google Generative AI API Key | Required for accessing Gemini models     |
| System Requirements        | Enough RAM to load embeddings / index     |

---

##  Installation & Setup

1. *Clone the repository*

    bash
    git clone https://github.com/Anisha123p/PDF-Reader.git
    cd PDF-Reader
    

2. *Create and activate a virtual environment*

    bash
    python3 -m venv .venv
    source .venv/bin/activate       # On macOS/Linux
    .\.venv\Scripts\Activate.ps1    # On Windows PowerShell
    

3. *Install project dependencies*

    bash
    pip install --upgrade pip
    pip install -r requirements.txt
    

4. *Configure environment variables*

    Copy .env.example (if exists) or open .env and ensure:

    env
    GOOGLE_API_KEY=your_google_api_key_here
    

---

##  Running the App

Launch the Streamlit app:

```bash
streamlit run main.py
