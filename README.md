# RAG-Documents-Q-A-Using-PDF-and-GROQ
This project implements a Retrieval-Augmented Generation (RAG) pipeline that allows users to upload PDF documents and interact with them using natural language. By combining the high-speed inference of the Groq LPU (Language Processing Unit) with the orchestration capabilities of LangChain.

🚀 Project Overview
Traditional LLMs are limited by their training data and can "hallucinate" when asked about specific or private documents. This application solves that by:

Retrieving relevant text chunks from your uploaded PDFs.

Augmenting the prompt with this specific context.

Generating an answer using state-of-the-art models (like Llama 3) via the Groq API.

🛠️ Tech Stack
LLM Provider: Groq Cloud 

Orchestration: LangChain

Frontend: Streamlit 

Vector Database:  ChromaDB

Embeddings: HuggingFace 

Document Loader: PyPDF / LangChain DirectoryLoader

📋 Key Features
Lightning Fast Inference: Powered by Groq for sub-second response times.

Source Citation: The model provides snippets or references to the exact page/section of the PDF used to generate the answer.

Persistent Storage: Vector embeddings can be saved locally to avoid re-processing the same document.

Interactive UI: A clean chat interface for seamless document exploration.
