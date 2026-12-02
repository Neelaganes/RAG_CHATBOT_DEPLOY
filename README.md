# Novatech Internal Assistant — RAG Chatbot

A lightweight, document-grounded chatbot built with **Streamlit**, **ChromaDB**, and **Groq**. It helps users ask questions about company products, policies, and procedures by retrieving relevant passages from a local text-based knowledge base and using them as context for an AI-generated response.

The application uses a Retrieval-Augmented Generation (RAG) workflow: it indexes text documents, retrieves the three most relevant chunks for a question, and sends the retrieved context to Groq's OpenAI-compatible chat API using the `openai/gpt-oss-120b` model.

> **Note:** The current application is configured with the name **Novatech Internal Assistant** in its Streamlit interface. Replace the name and sample knowledge-base content as needed when adapting it for another organization.

---

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation and Getting Started](#installation-and-getting-started)
- [Usage](#usage)
- [Adding or Updating Knowledge-Base Documents](#adding-or-updating-knowledge-base-documents)
- [Docker Deployment](#docker-deployment)
- [Configuration](#configuration)
- [Current Implementation Notes and Limitations](#current-implementation-notes-and-limitations)
- [Contributing](#contributing)
- [Support and Contact](#support-and-contact)
- [License](#license)

---

## Features

- **Document-based question answering:** Answers questions using content retrieved from the local company knowledge base.
- **Retrieval-Augmented Generation:** Combines document retrieval with an LLM response rather than relying only on the model's general knowledge.
- **Text-document ingestion:** Reads `.txt` files placed in the `_data/` directory.
- **Automatic chunk preparation:** Splits each text file into paragraphs using blank lines and skips short or separator-style paragraphs.
- **Vector search with ChromaDB:** Indexes document chunks and retrieves the top three matches for each question.
- **Groq-powered responses:** Calls the Groq API through the OpenAI Python SDK's compatible API interface.
- **Source visibility:** Displays the names of the source files used to build the answer.
- **Context inspection:** Lets users expand the response to inspect the retrieved text chunks.
- **Chat interface:** Provides a conversational interface and keeps message history in Streamlit session state.
- **Docker support:** Includes a Dockerfile for containerized execution.
- **Environment-based API key:** Loads the Groq API key from an environment variable rather than hard-coding it in the application.

## How It Works

The application follows this flow:

1. **Load documents:** On application execution, the app scans `_data/` and reads files ending in `.txt`.
2. **Prepare chunks:** Each file is split into paragraphs separated by blank lines. Paragraphs shorter than 50 characters and paragraphs beginning with `====` are skipped.
3. **Create the vector collection:** The paragraphs are added to a ChromaDB collection named `docs`, with the source filename saved as metadata.
4. **Accept a question:** The user submits a question through Streamlit's chat input.
5. **Retrieve context:** ChromaDB retrieves the three most relevant document chunks.
6. **Generate the answer:** The retrieved chunks and question are sent to Groq's `openai/gpt-oss-120b` model. The system prompt instructs the model to answer from the supplied context and to say when the context does not contain enough information.
7. **Show evidence:** The interface displays the answer, source filenames, and an expandable view of the retrieved chunks.

```text
             Local knowledge base
                  _data/*.txt
                       |
                       v
              Paragraph splitting
                       |
                       v
                ChromaDB index
                       |
                       |  User question
                       v
                Similarity search
                 (top 3 chunks)
                       |
                       v
           Retrieved context + question
                       |
                       v
             Groq chat completion
             openai/gpt-oss-120b
                       |
                       v
             Streamlit chat response
              + source filenames
              + retrieved chunks
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Application runtime (also used by the Docker image) |
| Streamlit | Chat user interface |
| ChromaDB | Vector storage and document retrieval |
| Groq API | Hosted language-model inference |
| OpenAI Python SDK | Sends chat-completion requests to Groq's OpenAI-compatible endpoint |
| python-dotenv | Loads environment variables from `.env` |
| Docker | Containerized deployment |

The repository's `requirements.txt` also pins FastAPI, Uvicorn, scikit-learn, NumPy, and Pydantic. These packages are not directly imported by the current `streamlit_app.py` entry point.

## Project Structure

```text
RAG_CHATBOT_DEPLOY/
│
├── _data/                 # Text files used as the assistant's knowledge base
│   └── *.txt
│
├── streamlit_app.py       # Streamlit UI and RAG pipeline
├── requirements.txt       # Pinned Python dependencies
├── Dockerfile             # Docker image configuration
├── .gitignore             # Excludes .env and Python bytecode
└── README.md              # Project documentation
```

## Prerequisites

Before running the project, make sure you have:

- **Python 3.11** (recommended to match the Docker base image).
- **pip** for installing Python packages.
- **Git** to clone the repository.
- A **Groq API key** with access to the configured model.
- The text documents you want the assistant to search, placed in `_data/`.

For Docker deployment, install Docker Desktop or Docker Engine instead of setting up the Python environment manually.

## Installation and Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Neelaganes/RAG_CHATBOT_DEPLOY.git
cd RAG_CHATBOT_DEPLOY
```

### 2. Create and activate a virtual environment

**Windows — Command Prompt:**

```bat
python -m venv .venv
.venv\Scripts\activate
```

**Windows — PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure the Groq API key

Create a file named `.env` in the project root:

```env
groq_api_key=YOUR_GROQ_API_KEY
```

Replace `YOUR_GROQ_API_KEY` with your actual key. The variable name is case-sensitive in the current application: use **`groq_api_key`** exactly as shown.

The `.gitignore` already excludes `.env`; do not commit API keys or other secrets.

### 5. Add knowledge-base documents

Place your `.txt` knowledge-base files inside the `_data/` directory. See [Adding or Updating Knowledge-Base Documents](#adding-or-updating-knowledge-base-documents) for the expected text format.

Make sure `_data/` exists before starting the application.

### 6. Run the application

```bash
streamlit run streamlit_app.py
```

Streamlit normally serves the application at:

```text
http://localhost:8501
```

Open that address in a browser and start asking questions about the content in your knowledge base.

## Usage

1. Start the application with `streamlit run streamlit_app.py`.
2. Open `http://localhost:8501` in your browser.
3. Enter a question in the chat box, for example:

   ```text
   What is the company's leave policy?
   ```

4. The application searches the indexed documents and generates an answer from the retrieved context.
5. Check the **Sources** caption to see which text files contributed to the response.
6. Expand **See context chunks used for answer** to inspect the passages supplied to the model.

Other example questions (the answers depend on what is present in your own `_data/` documents):

```text
What products does the company offer?

What is the procedure for requesting approval?

Summarize the customer support policy.
```

The application is designed to answer from the available document context. When the retrieved context does not contain enough information, its system prompt instructs the model to say that it does not have enough information.

## Adding or Updating Knowledge-Base Documents

The current ingestion code supports **plain-text `.txt` files only**.

- Put the files in `_data/`.
- Separate logical paragraphs with a blank line. Each qualifying paragraph becomes one retrieval chunk.
- Paragraphs with fewer than 50 characters are ignored.
- Paragraphs beginning with `====` are ignored.
- The source filename is stored with each chunk and shown in the chat response.

Example document (`_data/company_policies.txt`):

```text
LEAVE POLICY

Employees should submit leave requests through the designated internal process. Requests should be sent to the reporting manager before the planned leave whenever possible.

WORK FROM HOME POLICY

Employees may request remote work according to their team's operating guidelines. Approval should be obtained from the reporting manager before working remotely.
```

After adding or editing documents, rerun the Streamlit app so the knowledge base is indexed again. The current implementation rebuilds its ChromaDB collection during application execution; it does not maintain a persistent vector database between runs.

## Docker Deployment

The repository includes a Dockerfile based on `python:3.11-slim`. It installs the requirements, copies the Streamlit application and `_data/` directory, and starts Streamlit on port `8501`.

### 1. Build the image

Run this command from the project root:

```bash
docker build -t novatech-rag-assistant .
```

### 2. Run the container

Pass the `.env` file at runtime so the API key is available inside the container:

```bash
docker run --rm -p 8501:8501 --env-file .env novatech-rag-assistant
```

### 3. Open the application

Visit:

```text
http://localhost:8501
```

To stop the container, press `Ctrl+C` in the terminal running it. The `--rm` option removes the stopped container.

## Configuration

| Setting | Current value | Description |
|---|---|---|
| Environment variable | `groq_api_key` | Groq API key read by `python-dotenv` |
| Groq API base URL | `https://api.groq.com/openai/v1` | OpenAI-compatible Groq endpoint |
| Chat model | `openai/gpt-oss-120b` | Model used for answer generation |
| Temperature | `0.2` | Generation temperature configured in the source |
| Chroma collection | `docs` | Collection created for document chunks |
| Retrieval count | `3` | Number of chunks retrieved for each question |
| Knowledge-base path | `_data/` | Directory scanned for `.txt` files |
| Streamlit port | `8501` | Default local and Docker application port |

These values are currently defined in `streamlit_app.py` and `Dockerfile`; they are not all configurable through environment variables yet.

## Troubleshooting

| Problem | What to check |
|---|---|
| The app reports that `_data/` cannot be found | Run the command from the repository root and make sure the `_data/` directory exists. |
| No useful document chunks are indexed | Confirm that `_data/` contains `.txt` files and that the files include paragraphs of at least 50 characters. |
| Groq requests fail | Check that `.env` is in the project root, the variable is named `groq_api_key`, and the key is valid and permitted to use the configured model. |
| The local page does not open | Check the terminal output and confirm that port `8501` is available. |
| The Docker container cannot read the API key | Start it with `--env-file .env` and confirm that the file is present in the directory where you run `docker`. |
| Answers are incomplete or not grounded in the expected document | Inspect the displayed context chunks, then improve the wording/structure of the source text or add the missing information to the knowledge base. |

## Current Implementation Notes and Limitations

The following points describe the current code so users know what the project does—and does not—provide:

- **Text files only:** PDF, DOCX, HTML, and direct file uploads are not implemented in the current ingestion pipeline. Convert source material to `.txt` before adding it to `_data/`.
- **Ephemeral vector store:** The application uses `chromadb.EphemeralClient()`. The vector collection is held in memory rather than saved as a persistent database.
- **Indexing on Streamlit reruns:** RAG initialization is performed at the top level of the Streamlit script. Since Streamlit reruns the script after interactions, the current implementation recreates and repopulates the collection on reruns. This can add latency as the knowledge base grows. Caching initialization or using a persistent ChromaDB client would be useful future improvements.
- **Session-scoped chat history:** Messages are stored in `st.session_state`; there is no database-backed conversation history in the current implementation.
- **No authentication or role management:** The current Streamlit app does not implement user login, authorization, or per-user document access controls.
- **Context-limited answers:** The model receives the three retrieved chunks, not the entire knowledge base. Answer quality depends on the content and formatting of the indexed text.
- **Source granularity:** The interface displays source filenames and retrieved passages; it does not currently provide page numbers or line-level citations.
- **External model processing:** Retrieved document passages and the user's question are sent to Groq for response generation. Do not use confidential, personal, or regulated information unless you have approval to process it with the configured provider.
- **Public repository and data caution:** The Dockerfile copies `_data/` into the image, and this repository is public. Review the contents of `_data/` before committing or publishing the repository. Do not store proprietary company material, credentials, or personal information in a public repository.
- **Dependency cleanup opportunity:** Some packages listed in `requirements.txt` are not directly used by `streamlit_app.py`. Review and remove unnecessary dependencies only after confirming that doing so does not affect your intended deployment.

## Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork the repository.
2. Create a branch for your change:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. Make your changes and test the application locally.
4. Keep API keys, `.env` files, and private knowledge-base documents out of commits.
5. Commit your changes with a clear message:

   ```bash
   git add .
   git commit -m "Add: describe your change"
   ```

6. Push your branch and open a Pull Request against the `main` branch.
7. In the Pull Request description, explain the change, why it is needed, and how it was tested. Include screenshots for UI changes where useful.

For substantial changes—such as adding new file formats, changing the embedding/retrieval strategy, or introducing persistent storage—please describe the design and any configuration changes in the Pull Request.

## Support and Contact

For help, bug reports, or feature requests:

- **GitHub repository:** [Neelaganes/RAG_CHATBOT_DEPLOY](https://github.com/Neelaganes/RAG_CHATBOT_DEPLOY)
- **Issues:** [Open a GitHub issue](https://github.com/Neelaganes/RAG_CHATBOT_DEPLOY/issues)
- **Maintainer profile:** [@Neelaganes](https://github.com/Neelaganes)

When opening an issue, include the steps to reproduce the problem, your Python and operating-system versions, and the relevant error message. **Remove API keys, tokens, private document content, and other sensitive information** before sharing logs or screenshots.

## License

No `LICENSE` file was present in the repository root when this README was prepared. Add a license file if you intend to grant others explicit permission to use, modify, or distribute the project.
