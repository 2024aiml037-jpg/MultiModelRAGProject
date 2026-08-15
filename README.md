# MultiModel RAG Project

A Retrieval-Augmented Generation (RAG) application that supports multiple AI models and handles various document types including PDFs, images, and text files. The project leverages vector databases for semantic search and integrates with multiple LLM providers to enable intelligent question-answering over custom knowledge bases.

## Features

- Multi-model support (OpenAI, Google Gemini, Ollama, etc.)
- Document ingestion for PDFs, images, and plain text
- Vector store integration for semantic similarity search
- Conversational memory for multi-turn interactions
- Modular pipeline for easy model and retriever swapping

## Tech Stack

- **Language:** Python 3.12
- **LLM Frameworks:** LangChain / LlamaIndex
- **Vector Store:** ChromaDB / FAISS
- **Embedding Models:** OpenAI Embeddings / HuggingFace
- **LLM Providers:** OpenAI, Google Generative AI, Ollama
- **Document Loaders:** PyPDF2, Unstructured, Pillow
- **Environment Management:** uv

## Project Structure

```
MultiModelRAGProject/
├── .gitignore
├── README.md
├── requirements.txt
└── venv/
```

## Getting Started

### Prerequisites

- Python 3.12
- [uv](https://docs.astral.sh/uv/) — fast Python package and project manager

Install `uv` if not already installed:

```bash
pip install uv
```

### Setup

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd MultiModelRAGProject
   ```

2. **Create a virtual environment using Python 3.12**

   ```bash
   uv venv venv --python 3.12
   ```

3. **Activate the virtual environment**

   - Windows:
     ```bash
     .\venv\Scripts\Activate.ps1
     ```
   - macOS / Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**

   ```bash
   uv pip install -r requirements.txt
   ```

5. **Set up environment variables**

   Create a `.env` file in the project root and add your API keys:

   ```env
   OPENAI_API_KEY=your_openai_api_key
   GOOGLE_API_KEY=your_google_api_key
   ```

## Usage

```bash
python main.py
```

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License

[MIT](https://choosealicense.com/licenses/mit/)
