# Advanced RAG Techniques

A hands-on exploration of advanced **Retrieval-Augmented Generation (RAG)** techniques using **LangChain** and **LangGraph**.

This repository focuses on understanding RAG architectures, experimenting with different retrieval and generation strategies, and implementing intelligent workflows through practical notebooks.

Currently exploring **Self-RAG** and its retrieval, evaluation, and refinement mechanisms.

## 🚀 Current Focus: Self-RAG

Self-RAG (Self-Reflective Retrieval-Augmented Generation) is an advanced RAG approach that enables an LLM to decide when external retrieval is necessary and evaluate the quality and reliability of its generated responses.

The current implementation explores a workflow that combines conditional retrieval, document evaluation, answer generation, and iterative refinement.

## 🛠️ Tech Stack

- Python
- LangChain
- LangGraph
- Google Gemini (Gemini 2.5 Flash)
- FAISS
- Hugging Face Embeddings
- Pydantic

## 📚 Self-RAG: Concepts & Implementation

The repository currently contains seven notebooks exploring the implementation incrementally.

### 1. Document Processing & Retrieval

- Loading documents using `TextLoader`.
- Splitting documents using `RecursiveCharacterTextSplitter`.
- Generating embeddings using `sentence-transformers/all-MiniLM-L6-v2`.
- Creating a FAISS vector store.
- Retrieving relevant documents using similarity search.

### 2. Retrieval Decision

- Using an LLM to determine whether retrieval is necessary.
- Implementing structured output with Pydantic.
- Building conditional retrieval workflows.

### 3. Conditional Workflow with LangGraph

- Defining graph state using `TypedDict`.
- Creating nodes using `StateGraph`.
- Connecting nodes using normal and conditional edges.
- Routing between direct generation and retrieval.

### 4. Document Relevance Evaluation

- Evaluating retrieved documents using an LLM.
- Filtering documents based on their relevance to the user's question.
- Separating relevant documents from irrelevant ones.

### 5. Generation from Retrieved Context

- Generating responses using retrieved document context.
- Handling cases where relevant information is unavailable.
- Maintaining context-based answer generation.

### 6. Answer Support Evaluation (IsSUP)

- Checking whether generated answers are supported by retrieved context.
- Identifying fully supported, partially supported, and unsupported answers.
- Revising answers when they contain unsupported information.
- Implementing iterative verification with retry limits.

### 7. Answer Usefulness Evaluation (IsUSE) & Query Rewriting

- Evaluating whether the generated answer actually addresses the user's question.
- Rewriting retrieval queries when the answer is not useful.
- Repeating retrieval with an improved query.
- Implementing retry limits to prevent endless loops.

## 🔄 Workflow Overview

The current implementation combines the following stages:

```text
              User Question
                    |
                    v
           Decide Retrieval
                    |
           +--------+--------+
           |                 |
       No Retrieval       Retrieval
           |                 |
           v                 v
     Direct Answer     Retrieve Documents
                             |
                             v
                    Document Relevance
                             |
                   +---------+---------+
                   |                   |
              Relevant Docs       No Relevant Docs
                   |                   |
                   v                   v
             Generate Answer     No Answer Found
                   |
                   v
             IsSUP Evaluation
                   |
             +-----+------+
             |            |
          Supported    Unsupported/
                       Partial Support
             |            |
             |            v
             |       Revise Answer
             |            |
             |       Re-evaluate
             v
         IsUSE Evaluation
                   |
             +-----+------+
             |            |
           Useful      Not Useful
             |            |
             v            v
            END       Rewrite Query
                          |
                          v
                       Retrieve
```

## 📂 Repository Structure

```text
Advanced-RAG-Techniques/
│
├── self_rag_1.ipynb
├── self_rag_2.ipynb
├── self_rag_3.ipynb
├── self_rag_4.ipynb
├── self_rag_5.ipynb
├── self_rag_6.ipynb
├── self_rag_7.ipynb
│
├── notes.txt
└── README.md
```

## ⚙️ Setup

Clone the repository:

```bash
git clone https://github.com/AtharvaPandey-coder/Advanced-RAG-Techniques.git

cd Advanced-RAG-Techniques
```

Install the required packages:

```bash
pip install langchain langchain-core langchain-community langchain-text-splitters langgraph langchain-google-genai langchain-huggingface sentence-transformers faiss-cpu pydantic python-dotenv
```

Create a `.env` file in the repository root:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Keep your API key private and never commit your `.env` file.

The notebooks use `notes.txt` as the source document for retrieval experiments.

## 📈 Future Improvements

This repository is continuously evolving. Upcoming additions may include:

- [ ] Further Self-RAG improvements and experiments
- [ ] Additional advanced RAG architectures
- [ ] Adaptive RAG
- [ ] Corrective RAG (CRAG)
- [ ] Agentic RAG
- [ ] Retrieval evaluation and performance comparisons
- [ ] Improved retrieval and reranking strategies

## 🎯 Objective

The goal is to build a strong practical understanding of advanced RAG systems, learn how to design retrieval and evaluation workflows, and develop the ability to implement these architectures independently using LangChain and LangGraph.

**This repository is a work in progress and will be updated as new concepts, experiments, and implementations are added.**
