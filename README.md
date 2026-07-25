# AI Career Coach

An AI-powered Career Coach that analyzes resumes using Retrieval-Augmented Generation (RAG) and OpenAI to provide personalized career guidance, resume insights, and skill recommendations.

---

## Project Workflow

<p align="center">
  <img src="project-workflow.png" alt="Project Workflow" width="900">
</p>

---

# Overview

Finding strengths, weaknesses, missing skills, and improvement areas in a resume manually can be time-consuming. This project simplifies the process by using Artificial Intelligence and Retrieval-Augmented Generation (RAG).

The application accepts a resume in PDF format, extracts the content, converts it into vector embeddings, stores the embeddings in a FAISS vector database, retrieves the most relevant information, and generates personalized responses using the OpenAI API.

The main objective of this project is to help users understand their resumes better by providing AI-powered career guidance, skill analysis, and resume improvement suggestions.

---

# Features

- Upload resume in PDF format
- Extract text from uploaded resumes
- Split text into meaningful chunks
- Generate vector embeddings
- Store embeddings using FAISS
- Retrieve relevant information using RAG
- AI-powered resume analysis
- Skills analysis
- Education summary
- Experience summary
- Project analysis
- Career guidance
- Resume improvement suggestions
- Clean and user-friendly interface

---

# Project Architecture

```
                 Resume (PDF)
                      │
                      ▼
             Text Extraction
                      │
                      ▼
               Text Chunking
                      │
                      ▼
          Generate Vector Embeddings
                      │
                      ▼
          FAISS Vector Database
                      │
                      ▼
      Retrieve Relevant Resume Chunks
                      │
                      ▼
          Prompt Construction
                      │
                      ▼
              OpenAI Language Model
                      │
                      ▼
        AI Career Guidance & Analysis
```

---

# Technologies Used

- Python
- OpenAI API
- LangChain
- FAISS (Vector Database)
- Streamlit
- PyPDF2
- NumPy

---

# Project Structure

```
AI-Career-Coach/
│
├── templates/
│   ├── index.html
│   ├── ask.html
│   ├── results.html
│   ├── query_results.html
│   └── qa_results.html
│
├── uploads/
│
├── vector_index/
│   ├── index.faiss
│   └── index.pkl
│
├── app.py
├── requirements.txt
├── project-workflow.png
├── README.md
├── .gitignore
└── .env.example
```

---

# How It Works

### Step 1

The user uploads a resume in PDF format.

### Step 2

The application extracts all the text from the uploaded PDF.

### Step 3

The extracted text is divided into smaller chunks to improve retrieval accuracy.

### Step 4

Each text chunk is converted into vector embeddings.

### Step 5

The generated embeddings are stored in a FAISS vector database.

### Step 6

When a user asks a question or requests an analysis, the application retrieves the most relevant information from the vector database.

### Step 7

The retrieved information is combined with the user's query to create a detailed prompt.

### Step 8

The prompt is sent to the OpenAI model.

### Step 9

The AI generates personalized career guidance, resume feedback, and recommendations.

---

# Sample Analysis

The application can generate insights such as:

- Resume Summary
- Skills Analysis
- Technical Skills
- Soft Skills
- Missing Skills
- Education Summary
- Experience Summary
- Project Analysis
- Resume Improvement Suggestions
- Career Recommendations
- Interview Preparation Tips

---

# Installation

### Clone the repository

```bash
git clone https://github.com/vamsivirigineni/AI-Career-Coach.git
```

### Move into the project directory

```bash
cd AI-Career-Coach
```

### Create a virtual environment

```bash
python3 -m venv .venv
```

### Activate the virtual environment

#### macOS / Linux

```bash
source .venv/bin/activate
```

#### Windows

```bash
.venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Create a `.env` file

```
OPENAI_API_KEY=your_openai_api_key
```

### Run the application

```bash
streamlit run app.py
```

---

# Challenges Faced

While developing this project, I came across a few practical challenges.

- Extracting text accurately from different resume formats.
- Choosing the right chunk size for better retrieval.
- Improving the relevance of AI-generated responses.
- Integrating PDF processing, vector storage, and the OpenAI API.
- Handling invalid or empty resume uploads.

### How I Solved Them

- Tested the application with multiple resume formats.
- Experimented with different chunk sizes and overlap values.
- Refined prompts to improve response quality.
- Integrated each module individually before combining them.
- Added basic input validation and error handling.

---

# Future Improvements

Some features that can be be added in future versions include:

- Resume ATS Score
- Resume Ranking
- DOCX Resume Support
- Cover Letter Generation
- Job Recommendation System
- Interview Question Generator
- Resume Comparison
- Multi-language Support
- Cloud Deployment

---

# Learning Outcomes

Building this project helped me gain practical experience with:

- Retrieval-Augmented Generation (RAG)
- Vector Databases
- LangChain
- OpenAI API Integration
- Prompt Engineering
- Embedding Models
- PDF Processing
- Streamlit Application Development
- End-to-End AI Application Development

---

# Acknowledgements

This project was built as part of my learning journey to understand Retrieval-Augmented Generation (RAG), vector databases, and Large Language Models. It gave me hands-on experience in developing AI-powered applications by integrating modern tools and frameworks into a complete workflow.

---

# Author

## Vamsi Virigineni

**B.Tech in Electronics and Communication Engineering**

Passionate about Artificial Intelligence, Python Development, Machine Learning, and building AI-powered applications.

**GitHub:** https://github.com/vamsivirigineni

**LinkedIn:** https://www.linkedin.com/in/vamsi-virigineni/

---

## Thank You

Thank you for taking the time to explore this project.

I hope this project provides a clear understanding of how Retrieval-Augmented Generation (RAG) can be used to build intelligent AI-powered applications.

If you found this project helpful, consider giving it a ⭐ on GitHub.
