# Enhancing Large Language Models (LLMs) with Retrieval-Augmented Generation (RAG)

---

## Overview

This lab demonstrates how to build a **Retrieval-Augmented Generation (RAG)** pipeline to enhance the capabilities of **Large Language Models (LLMs)**. You'll learn how to collect, process, and query external data, then integrate it with an LLM to generate more accurate, context-aware responses.

---

## Objectives

By the end of this lab, you will:
1. Collect and preprocess data from web sources.
2. Create a searchable vector database using FAISS.
3. Query the database to retrieve relevant information.
4. Enhance an LLM's responses using retrieved data.

---

## Prerequisites

1. Python 3.10 or later installed.
2. Familiarity with basic Python concepts.
3. Installed Python libraries:
   - `requests`
   - `beautifulsoup4`
   - `langchain`
   - `langchain-huggingface`
   - `faiss-cpu`

Install required libraries using:
```markdown
pip install requests beautifulsoup4 langchain langchain-huggingface faiss-cpu
Lab Steps
Step 1: Setting Up the Environment
Objective: Install required libraries and ensure compatibility.

markdown
Copy code
# Install libraries and check Python version
!pip install requests beautifulsoup4 langchain langchain-huggingface faiss-cpu --quiet

import sys
print(f"Python version: {sys.version}")
Step 2: Data Collection
Objective: Crawl a website and extract relevant data.

Tools: requests, BeautifulSoup

markdown
Copy code
import requests
from bs4 import BeautifulSoup
from urllib.parse import urljoin

def crawl_website(url, max_links=100):
    links = []
    visited = set()
    try:
        response = requests.get(url)
        response.raise_for_status()
        soup = BeautifulSoup(response.text, "html.parser")
        for link in soup.find_all("a", href=True):
            full_url = urljoin(url, link['href'])
            if full_url not in visited and len(links) < max_links:
                visited.add(full_url)
                links.append(full_url)
    except Exception as e:
        print(f"Error: {e}")
    return links

# Example: Crawl a website
crawled_links = crawl_website("https://paperswithcode.com/sota", max_links=50)
print(crawled_links[:5])  # Display the first 5 crawled links
Step 3: Preprocessing Data
Objective: Clean the raw HTML content into usable text chunks.

Tools: BeautifulSoup

markdown
Copy code
def preprocess_data(links):
    cleaned_data = []
    for url in links:
        try:
            response = requests.get(url)
            response.raise_for_status()
            soup = BeautifulSoup(response.text, "html.parser")
            for script_or_style in soup(["script", "style"]):
                script_or_style.decompose()
            text = soup.get_text(strip=True)
            cleaned_data.extend(text.split("\n"))
        except Exception as e:
            print(f"Error: {e}")
    return [chunk for chunk in cleaned_data if len(chunk) > 50]

# Example: Preprocess crawled data
cleaned_chunks = preprocess_data(crawled_links)
print(cleaned_chunks[:5])  # Display first 5 cleaned chunks
Step 4: Generating Embeddings
Objective: Convert text chunks into vector embeddings.

Tools: langchain-huggingface

markdown
Copy code
from langchain_huggingface import HuggingFaceEmbeddings

def generate_embeddings(chunks, model_name="sentence-transformers/all-MiniLM-L6-v2"):
    embedding_model = HuggingFaceEmbeddings(model_name=model_name)
    return [embedding_model.embed_query(chunk) for chunk in chunks]

# Generate embeddings
embeddings = generate_embeddings(cleaned_chunks)
print(f"Generated {len(embeddings)} embeddings.")
Step 5: Storing Embeddings in FAISS
Objective: Store embeddings in a FAISS vector database for efficient retrieval.

Tools: faiss, langchain

markdown
Copy code
from langchain.vectorstores import FAISS

def store_embeddings(chunks, embeddings, path="faiss_index"):
    vector_db = FAISS.from_texts(texts=chunks, embedding=HuggingFaceEmbeddings("sentence-transformers/all-MiniLM-L6-v2"))
    vector_db.save_local(path)
    return vector_db

# Store embeddings in FAISS
vector_db = store_embeddings(cleaned_chunks, embeddings)
Step 6: Querying the FAISS Database
Objective: Retrieve the most relevant documents based on a query.

markdown
Copy code
def query_database(vector_db, query, top_k=5):
    return vector_db.similarity_search(query, k=top_k)

# Query FAISS
query_results = query_database(vector_db, "What is image classification?")
for i, result in enumerate(query_results, start=1):
    print(f"Result {i}: {result.page_content}")
Step 7: Enhancing the LLM
Objective: Combine the retrieved information with the LLM for enhanced responses.

Tools: langchain, HuggingFaceHub

markdown
Copy code
from langchain.llms import HuggingFaceHub
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

# Load LLM
llm = HuggingFaceHub(repo_id="mistral-7b", api_key="your_api_key")

# Create prompt template
prompt_template = PromptTemplate(
    input_variables=["query", "context"],
    template="Question: {query}\n\nContext:\n{context}\n\nAnswer:"
)

# Generate response
retrieved_text = "\n".join([result.page_content for result in query_results])
response = llm.generate(prompt_template.format(query="What is image classification?", context=retrieved_text))
print(response)
Lab Complete!
You have successfully built a Retrieval-Augmented Generation (RAG) pipeline to enhance LLM responses.

vbnet
Copy code

This Markdown format ensures both the step descriptions and the code blocks are fully included in plain text Markdown, making it simple for you to copy and paste into a single Wiki page.





