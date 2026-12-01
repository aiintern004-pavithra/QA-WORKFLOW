
# Institute360 - Intelligent Question Answering Workflow

## Project Overview

The Institute360 Question Answering (QA) Workflow is an intelligent Retrieval-Augmented Generation (RAG) application that allows users to ask natural-language questions and retrieve relevant information from an existing knowledge base.

The application uses Ollama for text embeddings and answer generation, Qdrant as the vector database, and Streamlit to provide an interactive user interface.

It retrieves relevant information from the existing ingested datasets and uses the Llama 3.2 language model to generate context-based answers.

## Project Objectives

- Retrieve relevant information using semantic search.
- Convert user questions into vector embeddings.
- Search the existing Qdrant vector database.
- Retrieve relevant document chunks.
- Apply metadata filtering and optional lexical reranking.
- Generate answers using the Llama 3.2 language model.
- Display source references for retrieved information.
- Maintain conversation history.
- Monitor workflow execution time and model performance.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Interactive web application |
| Ollama | Local AI model execution |
| nomic-embed-text | Text embedding generation |
| Llama 3.2 | Answer generation |
| Qdrant | Vector database |
| NumPy | Numerical operations |
| Requests | API communication |
| SQLite | Conversation history storage |

## Models and Configuration

### Embedding Model

- Model: `nomic-embed-text:latest`
- Vector Dimensions: 768
- Purpose: Converts user questions into numerical vector representations.

### Generation Model

- Model: `llama3.2:latest`
- Purpose: Generates natural-language answers using retrieved context.

### Qdrant Configuration

- Database: Qdrant
- Collection Name: `institute360_knowledge`
- Vector Dimensions: 768
- Distance Metric: Cosine
- Existing Vector Count: 25,853

**Note:** The QA workflow connects to the existing Qdrant collection created by the data ingestion workflow. It does not perform data ingestion or recreate the collection.

## System Architecture

The QA workflow follows a Retrieval-Augmented Generation (RAG) architecture.

1. User enters a natural-language question.
2. The question is converted into an embedding.
3. The embedding is sent to Qdrant.
4. Qdrant performs semantic similarity search.
5. Metadata filters are applied.
6. Relevant document chunks are retrieved.
7. Optional lexical reranking reorders the retrieved results.
8. Retrieved content is added to the prompt.
9. Llama 3.2 generates an answer.
10. Source references are prepared and displayed.
11. Conversation history and execution metrics are stored.

## 11-Stage QA Workflow

| Stage | Process | Description |
|---|---|---|
| 1 | Question Reception | Receives the user's question. |
| 2 | Input Validation | Validates the question and conversation ID. |
| 3 | Question Embedding | Generates vector embeddings using Ollama. |
| 4 | Qdrant Search | Searches the existing vector database. |
| 5 | Metadata Filtering | Applies dataset-level filtering. |
| 6 | Top-K Retrieval | Retrieves relevant document chunks. |
| 7 | Reranking | Optionally reorders results using lexical relevance. |
| 8 | Prompt Construction | Combines retrieved context with the question. |
| 9 | LLM Generation | Generates an answer using Llama 3.2. |
| 10 | Source References | Prepares source information for display. |
| 11 | History Storage | Saves conversations using SQLite. |

## Project Structure

```text
QA WORKFLOW/
│
├── qa workflow.py
│
├── institute360_qa_history.db
│
├── logs/
│   └── qa_workflow.log
│
└── README.md
```

Note: The SQLite database and log file are generated automatically when the application runs.

## Prerequisites

Before running the application, ensure that the following are installed:

- Python 3.10 or later
- Ollama
- Qdrant running through Docker
- Streamlit
- Required Python libraries

The following Ollama models must be available:

```powershell
ollama list
```

Expected models:

```text
nomic-embed-text:latest
llama3.2:latest
```

## Installation

### Step 1: Install Python Dependencies

Open PowerShell in the QA WORKFLOW folder and execute:

```powershell
python -m pip install streamlit qdrant-client requests numpy
```

### Step 2: Start Ollama

Ensure Ollama is running.

If it is not already running, start it using:

```powershell
ollama serve
```

Check the installed models:

```powershell
ollama list
```

### Step 3: Start Qdrant

Ensure that the existing Qdrant Docker container is running.

Check the container:

```powershell
docker ps
```

Open the Qdrant dashboard:

```text
http://localhost:6333/dashboard
```

### Step 4: Run the QA Application

Navigate to the QA WORKFLOW folder:

```powershell
cd "C:\Users\pavit\Downloads\QA WORKFLOW"
```

Run the application:

```powershell
streamlit run "qa workflow.py"
```

The Streamlit application will open in your browser.

Default local address:

```text
http://localhost:8501
```

## Application Features

### 1. Connection Status

The application checks the availability of:

- Ollama connection
- Embedding model
- Generation model
- Qdrant connection

### 2. Semantic Search

The application converts the user's question into a vector embedding and searches the existing Qdrant knowledge base to retrieve relevant information.

### 3. Dataset Filtering

Users can select a dataset to narrow down the search.

Available datasets include:

- IBM_HR_Employee_Attrition
- HR_Dataset_V14
- Job_Change_Training
- Job_Change_Test
- Job_Change_Sample_Submission
- Data_Science_Salaries
- AI_Job_Skills

### 4. Top-K Retrieval

The application retrieves the most relevant document chunks based on vector similarity.

Users can adjust the number of retrieved chunks using the Top-K setting.

### 5. Lexical Reranking

An optional lexical reranking mechanism reorders retrieved chunks using keyword overlap and vector similarity scores.

### 6. AI Answer Generation

The retrieved context is passed to Llama 3.2 through the Ollama API.

The language model generates a natural-language response based on the available retrieved information.

### 7. Source References

The application displays information about the retrieved sources, including:

- Dataset name
- File name
- Source file
- Row number
- Chunk number
- Similarity score

### 8. Conversation History

Conversation history is stored locally using SQLite.

Users can review previous conversations and delete selected conversation records.

### 9. System Diagnostics

The diagnostics section displays:

- Ollama configuration
- Installed models
- Qdrant collection statistics
- Conversation database statistics
- System configuration details

### 10. Execution Monitoring

The application displays the execution time for individual workflow stages and total execution time.

It also provides available LLM performance metrics.

## Example Questions

The following questions can be tested using the QA application.

### HR and Employee Attrition

1. What factors influence employee attrition in the HR dataset?
2. Which employee groups have higher attrition?
3. How does job satisfaction relate to employee attrition?

### Job Change and Recruitment

4. What factors influence a candidate's decision to change jobs?
5. What are the important features in the job change training dataset?
6. What information is available in the job change dataset?

### Data Science Salaries

7. What are the different job titles available in the data science salary dataset?
8. How do experience levels relate to data science salaries?
9. What employment types are represented in the salary dataset?

### AI and Job Skills

10. What technical skills are required for AI-related jobs?
11. Which skills are commonly mentioned in AI job descriptions?
12. What are the major skills required for data science professionals?

Note: The accuracy and completeness of answers depend on the information available in the retrieved dataset records.

## API Integration

The application communicates with Ollama through its local HTTP API.

### Embedding API

```text
POST http://localhost:11434/api/embed
```

Used to generate embeddings for user questions.

### Chat API

```text
POST http://localhost:11434/api/chat
```

Used to generate answers using the Llama 3.2 model.

### Qdrant Connection

```text
http://localhost:6333
```

Used to search the existing vector collection.

## Data Storage

The application uses SQLite to maintain conversation history.

Database file:

```text
institute360_qa_history.db
```

The database stores:

- Conversation IDs
- User questions
- AI-generated answers
- Message timestamps
- Available source metadata

## Troubleshooting

### 1. Ollama Connection Error

Ensure Ollama is running.

```powershell
ollama list
```

### 2. Embedding Model Not Available

Check whether the embedding model is installed.

```powershell
ollama list
```

### 3. Generation Model Not Available

Check the installed generation model:

```powershell
ollama list
```

The application expects:

```text
llama3.2:latest
```

### 4. Qdrant Connection Error

Check whether the Docker container is running.

```powershell
docker ps
```

Verify the Qdrant dashboard:

```text
http://localhost:6333/dashboard
```

### 5. Streamlit Application Error

Restart the application:

```powershell
streamlit run "qa workflow.py"
```

## Important Notes and Limitations

- The QA workflow uses the existing `institute360_knowledge` collection.
- It does not modify or delete the existing vectors.
- The embedding model and vector dimensions must match the ingestion workflow.
- Retrieval is based on the configured Top-K results and similarity threshold.
- Lexical reranking is a lightweight heuristic, not a trained reranking model.
- Generated answers depend on the relevance and completeness of retrieved context.
- Dataset filtering is not a substitute for authenticated user-level or document-level access control.
- Conversation history is stored locally using SQLite.

## Expected Outcome

After successful execution, users can:

- Ask questions in natural language.
- Retrieve relevant information from the existing knowledge base.
- Generate AI-powered answers using Llama 3.2.
- View retrieved source references.
- Filter searches by dataset.
- Review conversation history.
- Monitor retrieval and answer-generation performance.

## Conclusion

The Institute360 QA Workflow demonstrates an intelligent Retrieval-Augmented Generation system that combines semantic search, vector database retrieval, and Large Language Model-based answer generation.

By integrating Ollama, Qdrant, and Streamlit, the application provides an interactive way to retrieve and understand information from multiple datasets using natural-language questions.
