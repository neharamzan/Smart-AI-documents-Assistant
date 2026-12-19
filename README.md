# 🤖 Smart AI Document Assistant
### AI-Powered Document Question Answering System using Retrieval-Augmented Generation (RAG)

## 📌 Project Overview

Smart AI Document Assistant is an AI-powered application that allows users to upload documents and ask questions about their content.

Instead of manually reading lengthy documents, users can simply upload a PDF, TXT, or DOCX file and ask questions. The system retrieves relevant information from the uploaded document and generates answers using Natural Language Processing (NLP) and a Large Language Model (LLM).

The project uses Retrieval-Augmented Generation (RAG) to provide document-based answers with source references.

## 🎯 Project Objectives

- Develop an intelligent document question-answering system.
- Allow users to upload PDF, TXT, and DOCX documents.
- Extract and clean text from uploaded files.
- Divide documents into smaller text chunks.
- Retrieve relevant information using semantic search.
- Generate AI-powered answers using a language model.
- Display document sources with generated answers.
- Provide an interactive chatbot interface.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| NumPy | Numerical operations |
| Pandas | Data handling and evaluation |
| Scikit-learn | TF-IDF vectorization |
| FAISS | Vector database and similarity search |
| Hugging Face Transformers | Language model integration |
| FLAN-T5 Small | Text generation |
| PyPDF | PDF text extraction |
| Python-docx | Word document extraction |
| Gradio | Interactive web interface |
| PyTorch | Deep learning framework |

## ⚙️ How the System Works

1. **Document Upload:** Users upload PDF, TXT, or DOCX files.
2. **Text Extraction:** The system extracts text from uploaded documents.
3. **Text Cleaning:** Unnecessary spaces and formatting are cleaned.
4. **Text Chunking:** Documents are divided into smaller sections with overlapping text.
5. **Text Vectorization:** TF-IDF converts text into numerical representations.
6. **Vector Database:** FAISS stores the vectors for efficient similarity searching.
7. **Question Processing:** Users enter questions through the chatbot.
8. **Information Retrieval:** The system retrieves the three most relevant text chunks.
9. **AI Answer Generation:** FLAN-T5 Small generates an answer using the retrieved context when the model is available.
10. **Result Display:** The chatbot displays the answer, document sources, and retrieved chunk information.

## 🧠 AI Methodology

This project implements Retrieval-Augmented Generation (RAG).

RAG combines two main processes:

- **Retrieval:** Finds relevant information from uploaded documents.
- **Generation:** Uses a language model to generate an answer based on retrieved information.

The project also includes prompt engineering techniques such as Few-Shot Prompting and Structured Prompting.

## 🧪 Testing & Evaluation

The project includes testing with multiple questions to evaluate:

- Answer generation.
- Relevant source retrieval.
- Number of retrieved text chunks.
- Different prompt strategies.

A prompt comparison is also implemented to compare Few-Shot and Structured Prompting.

## 💻 Installation & Execution

Install the required libraries:

```bash
pip install numpy pandas scikit-learn faiss-cpu pypdf python-docx gradio transformers sentencepiece torch
```

Open the notebook in Google Colab and execute the cells in order.

Upload your document when prompted, wait for processing, and use the Gradio chatbot to ask questions.

## ✨ Key Features

- Multiple document format support.
- AI-based document question answering.
- RAG-based information retrieval.
- TF-IDF vectorization.
- FAISS vector database.
- Hugging Face language model integration.
- Interactive Gradio chatbot.
- Source-aware answers.
- Prompt engineering comparison.
- Testing and evaluation.

## 🚀 Future Improvements

- Support for more document formats.
- Improved multilingual question answering.
- More advanced embedding models.
- Persistent document storage.
- User authentication.
- Conversation history.
- Improved answer evaluation.

## 👩‍💻 Author

Developed as an Artificial Intelligence and Natural Language Processing project.

**Project Name:** Smart AI Document Assistant

**Core Technologies:** Python, RAG, FAISS, Hugging Face Transformers, and Gradio.

---

⭐ If you find this project interesting, feel free to explore and contribute!
