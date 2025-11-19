# Retrieval Augmented Generation(RAG)

RAG is an AI technique that combines LLM (Large Language Model) with external knowledge base (external data) to create a more accurate and up-to-date answers when a query asked to the LLM.

## RAG Pipeline Steps:
1. Data Ingesition Pipeline
2. Query Retrieval Pipeline 

## How RAG Works?

### Retriever:
When user asked a query, the RAG system used a retrieval method to find a relevant information from a knowledge base that is seperate from a LLM Training Process

### Augmented:
The retriever provides the context (retrieved) information and then give it to the LLM along with a prompt.

### Generation: 
LLM generated a more accurate answer based on original user query and retrieved information get from retriever


## How to run?
### Step 1 : Clone the github repository
```Clone the repository```

### Step 2 : Create conda enviroments and activate
Create enviroments

```conda create -n env_rag python=3.11.0 y```

Activate enviroments

```conda activate env_rag```
### Step 3 : install the requirements.txt file
```pip install -r requirement.txt```

### Step 4 : Add your custom data files into "pdf_data" folder

### Step 5 : Run the RAG_pipeline_scratch.ipynb file
