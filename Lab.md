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

```bash
pip install requests beautifulsoup4 langchain langchain-huggingface faiss-cpu
'''
---

## Step 1: Setting Up the Environment

**Objective:** Install required libraries and ensure compatibility.

```python
# Install libraries and check Python version
!pip install requests beautifulsoup4 langchain langchain-huggingface faiss-cpu --quiet

import sys
print(f"Python version: {sys.version}")
