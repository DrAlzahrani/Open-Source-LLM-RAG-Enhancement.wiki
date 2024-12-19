<div style="border-top: 8px solid black; margin: 20px 0;"></div>

# 🧠 Enhancing Large Language Models (LLMs) Using Retrieval-Augmented Generation (RAG): A Beginner-Friendly Lab

<div style="border-top: 8px solid black; margin: 20px 0;"></div>


## 🚀 **Introduction**

This tutorial focuses on two key concepts:  

1. **Large Language Models (LLMs)**:  
   These are advanced artificial intelligence (AI) systems capable of understanding and generating human-like text. Examples include ChatGPT, GPT-4, and other AI tools that can process vast amounts of language data.  

2. **Retrieval-Augmented Generation (RAG)**:  
   RAG is a method that improves the capabilities of LLMs by integrating a retrieval system. This means the model can "look up" relevant information in a database or document repository while generating responses, making its answers more accurate and contextually rich.

---

By combining these two powerful tools, we can create systems that are not only intelligent but also capable of reasoning with real-world data and context. 

---

### Why Learn This?

🔍 **Understand RAG**: Learn how retrieval improves the performance of LLMs.  
⚙️ **Hands-On Practice**: Build a practical system step-by-step.  
🎯 **Beginner Friendly**: No prior experience needed—we’ll explain everything along the way!

---

### What You'll Need:
- Basic knowledge of Python 🐍 (optional but helpful)  
- A working Jupyter Notebook environment 📒  
- Curiosity to learn something new! 🌟


<div style="border-top: 8px solid black; margin: 20px 0;"></div>

# 🧠 Step 1: Introduction and Prerequisites

<div style="border-top: 8px solid black; margin: 20px 0;"></div>


## 🤔 What Are We Building?

In this tutorial, we will create a **chatbot** that intelligently answers questions by retrieving relevant information from a website. The chatbot combines **Large Language Models (LLMs)** and a **vector database** for accurate and context-aware responses.

---

## ✨ Key Features of the Chatbot:

- 🌐 **Web Content Retrieval**: Extracts and processes data from a website.  
- 🧠 **Contextual Answering**: Matches user queries with the most relevant content using embeddings.  
- 📊 **Transparent Sources**: Provides references for its answers, ensuring trustworthiness.  
- ⚙️ **Automated Setup**: A single script sets up everything for you!

---

## 🛠️ Prerequisites

No need to install libraries or configure your environment manually! Everything is handled by the provided Docker script. Here's all you need:

1. **Docker Installed**:  
   - Ensure Docker is installed. If not, download it from [Docker's official website](https://www.docker.com/).  
2. **Docker Port Availability**:  
   - Ensure port `8888` is free. The script will automatically clean up this port if it's in use.  
3. **Groq API Key**:  
   - Obtain an API key to access Groq’s language model. Register [here](https://groq.com/).

---

## 🔗 How It Works

The chatbot relies on:
- **LLMs (Large Language Models)**: Generate natural, human-like responses.  
- **Vector Database (Milvus)**: Stores and retrieves relevant information efficiently.  
- **Embeddings**: Converts text into numerical vectors for similarity searches.  
- **HTML Parsing**: Processes web pages to extract meaningful content.

---

### 🐳 Running the Chatbot

To set up and run the chatbot:
1. Open your terminal.  
2. Execute the provided script:
   ```bash
   bash docker_image_setup.sh


<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 📦 Step 2: Importing and Explaining Required Libraries

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 📚 Why Are Libraries Important?

Python libraries provide ready-made tools to simplify complex tasks. This project uses several specialized libraries to:
- Manage database operations.
- Load, clean, and process web content.
- Embed text into vectors for similarity matching.
- Create chat prompts and interactions.

---

## 🔗 Required Libraries and Their Purpose

Below is a list of the libraries used in this project, along with their purposes:

| Library                                         | Purpose                                                                                   |
|-------------------------------------------------|-------------------------------------------------------------------------------------------|
| `os`                                            | Interface for file and directory operations.                                              |
| `pymilvus`                                      | Connect to the **Milvus vector database** and perform database operations.                |
| `langchain.chains.combine_documents`            | Combine multiple documents into a single context for chatbot interactions.                |
| `langchain.schema.Document`                    | Represent text data along with its metadata.                                              |
| `langchain_core.prompts.ChatPromptTemplate`     | Define chatbot prompts and interactions.                                                  |
| `langchain_groq.chat_models.ChatGroq`           | Interface for interacting with **Groq’s language model**.                                 |
| `langchain_milvus.Milvus`                       | Integrate the **Milvus vector database** with LangChain components.                       |
| `langchain_community.document_loaders.RecursiveUrlLoader` | Recursively download content from a website.                                       |
| `beautifulsoup4` (`BeautifulSoup`)              | Parse and extract meaningful text from HTML content.                                      |
| `langchain_text_splitters.RecursiveCharacterTextSplitter` | Split large text into smaller chunks for processing.                                   |
| `langchain_huggingface.HuggingFaceEmbeddings`   | Load pre-trained embedding models to convert text into numerical vectors.                 |

---

## 📝 Code Snippet: Importing Libraries

Here’s how you import these libraries in the code:

```python
# Import all required libraries for the chatbot

# Operating system interface for file/directory operations
import os

# Milvus database connection and utility functions
from pymilvus import connections, utility

# LangChain components
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain.schema import Document
from langchain_core.prompts import ChatPromptTemplate
from langchain_groq.chat_models import ChatGroq
from langchain_milvus import Milvus
from langchain_community.document_loaders import RecursiveUrlLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_huggingface import HuggingFaceEmbeddings

# Library for parsing HTML content
from bs4 import BeautifulSoup
```

<div style="border-top: 8px solid black; margin: 20px 0;"></div>


## 🔧 Step 3: Constants and Initial Setup

<div style="border-top: 8px solid black; margin: 20px 0;"></div>


## 🛠️ Defining Key Constants

Before diving into the functionality of the chatbot, let’s define the constants used throughout the code. Constants are variables whose values remain unchanged and help make the code more readable and maintainable.

Here are the key constants defined in this project:

1. **WEBSITE_URL**:  
   - Represents the base URL of the website we’ll use as our knowledge base.  
   - **Example**: `'https://www.csusb.edu/its'`.  
   - This is where the chatbot retrieves its information.

2. **DATABASE_PATH**:  
   - Specifies the path where the vector database (Milvus) stores its data.  
   - **Example**: `'milvus/jupyter_milvus_vector3.db'`.  
   - Ensures persistence of knowledge across sessions.

3. **EMBEDDING_MODEL**:  
   - Name of the pre-trained embedding model used to convert text into numerical vectors for similarity matching.  
   - **Example**: `'sentence-transformers/all-MiniLM-L12-v2'`.  
   - This model ensures efficient and accurate text embeddings.

---

## 📋 Code Snippet for Constants

Here’s the code defining these constants:

```python
# URL of the website we'll use as our knowledge base
WEBSITE_URL = 'https://www.csusb.edu/its'

# Path where we'll store our vector database files
DATABASE_PATH = "milvus/jupyter_milvus_vector3.db"

# Name of the embedding model we'll use to convert text to vectors
EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L12-v2"
```


<div style="border-top: 8px solid black; margin: 20px 0;"></div>


## 🗄️ Step 4: Setting Up the Vector Database

<div style="border-top: 8px solid black; margin: 20px 0;"></div>


## 📚 What Is a Vector Database?

A **vector database** is a specialized database designed to store and retrieve data based on numerical vectors. In this project, we use **Milvus**, an open-source vector database, to:
- Efficiently store information from the knowledge base.
- Retrieve relevant information for chatbot responses using similarity matching.

---

## 🛠️ Key Functions for Database Setup

1. **`setup_vector_database()`**  
   - Checks if the vector database is connected and initializes the database.  
   - Ensures the collection (a container for vectors) exists or creates one if needed.

---

## 📋 Code Snippet: Setting Up the Vector Database

Here’s how the database setup is implemented:

```python
from pymilvus import connections, utility

def setup_vector_database(database_path):
    """Sets up the vector database connection"""
    # Create the parent directory for the database if it doesn't exist
    os.makedirs(os.path.split(database_path)[0], exist_ok=True)
    
    # Connect to the Milvus database using the provided path
    connections.connect(
        alias="default",        # Use the default connection alias
        uri=database_path       # Specify the database location
    )
    
    # Check if the 'IT_support' collection exists
    if not utility.has_collection("IT_support"):
        print("Collection does not exist. You'll need to create it later.")
        return False
    return True
```

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 🔢 Step 5: Setting Up the Embedding Model

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 📚 What Is an Embedding Model?

An **embedding model** converts text into numerical vectors that capture the meaning and context of the text. These vectors enable:
- **Similarity Matching**: Finding similar texts by comparing vector distances.
- **Efficient Retrieval**: Powering search and recommendation systems.

In this project, we use the **HuggingFace pre-trained model**:  
`sentence-transformers/all-MiniLM-L12-v2`.  
This model is lightweight and efficient, making it ideal for chatbot applications.

---

## 🛠️ Key Functions for Embedding Setup

1. **`create_embedding_model()`**  
   - Initializes and returns the embedding model using the HuggingFace library.  

---

## 📋 Code Snippet: Creating the Embedding Model

Here’s how the embedding model setup is implemented:

```python
from langchain_huggingface import HuggingFaceEmbeddings

def create_embedding_model():
    """Creates the text embedding model"""
    # Initialize and return a HuggingFace embeddings model
    return HuggingFaceEmbeddings(
        model_name="sentence-transformers/all-MiniLM-L12-v2"
    )
```

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 🧹 Step 6: Cleaning and Processing Web Content

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 📚 Why Clean Web Content?

When working with data from the web, raw HTML content often contains unnecessary elements like scripts, styles, headers, and footers. Cleaning and processing this content is essential to:
- Extract meaningful text.
- Remove irrelevant or redundant information.
- Prepare data for embedding and retrieval.

---

## 🛠️ Key Functions for Cleaning Web Content

1. **`clean_webpage_text(html_content)`**  
   - Parses raw HTML content.  
   - Removes unwanted elements (e.g., `<script>`, `<style>`).  
   - Extracts and formats readable text.

2. **`download_website_content()`**  
   - Uses a recursive URL loader to download pages from a given website.  
   - Processes and cleans each page using `clean_webpage_text()`.  
   - Converts cleaned text into `Document` objects with metadata.

---
## 📋 Code Snippets for Cleaning and Processing

### Cleaning HTML Content
```python
from bs4 import BeautifulSoup

def clean_webpage_text(html_content):
    """Cleans HTML content to extract readable text"""
    soup = BeautifulSoup(html_content, 'html.parser')  # Parse the HTML content
    
    # Remove unwanted HTML elements
    for element in soup(['script', 'style', 'header', 'footer', 'nav']):
        element.decompose()
    
    # Extract main content if available
    main_content = soup.find('main')
    text = main_content.get_text('\n') if main_content else soup.get_text('\n')
    
    # Clean and format lines
    lines = [line.strip() for line in text.splitlines() if line.strip()]
    return '\n'.join(lines)


### Downloading Web Content
```python
from langchain_community.document_loaders import RecursiveUrlLoader
from langchain.schema import Document

WEBSITE_URL = 'https://www.csusb.edu/its'

def download_website_content():
    """Downloads and processes website content"""
    loader = RecursiveUrlLoader(
        url=WEBSITE_URL,  # Starting URL
        prevent_outside=True,  # Don't follow links to other domains
        base_url=WEBSITE_URL  # Base URL for relative links
    )
    
    # Download pages and clean them
    pages = loader.load()
    cleaned_pages = []
    
    for page in pages:
        clean_text = clean_webpage_text(page.page_content)
        cleaned_pages.append(Document(
            page_content=clean_text,
            metadata=page.metadata  # Preserve metadata like URL
        ))
    return cleaned_pages
```

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## ✂️ Step 7: Splitting Text into Chunks

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 📚 Why Split Text into Chunks?

Large text documents can be challenging to process and embed efficiently. Splitting text into manageable chunks:
- Reduces memory and processing overhead.
- Increases the accuracy of embeddings and similarity matching.
- Ensures better retrieval by dividing the information into smaller, focused segments.

---

## 🛠️ Key Function for Splitting Text

1. **`split_into_chunks(documents)`**  
   - Uses a recursive text splitter to break down cleaned documents into smaller pieces.  
   - Configurable chunk size and overlap to optimize text segmentation.

---

## 📋 Code Snippet: Splitting Text into Chunks

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

def split_into_chunks(documents):
    """Splits documents into smaller pieces for processing"""
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=1000,        # Maximum size of each text chunk
        chunk_overlap=300,      # Overlap between chunks for context continuity
        is_separator_regex=False  # Disable regex-based splitting
    )
    return splitter.split_documents(documents)
```

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 💬 Step 8: Creating Chatbot Prompts

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 📚 Why Are Prompts Important?

A **prompt** defines how the chatbot interacts with users and generates responses. In this project, prompts are used to:
- Guide the chatbot’s behavior.
- Structure the interaction by providing clear instructions and context.
- Ensure that responses are accurate and aligned with the provided knowledge base.

---

## 🛠️ Key Function for Creating Prompts

1. **`create_chatbot_prompt()`**  
   - Defines a system message to establish the chatbot’s behavior.  
   - Includes a human message template to structure the user’s input and the chatbot’s context.

---

## 📋 Code Snippet: Defining the Chatbot Prompt

```python
from langchain_core.prompts import ChatPromptTemplate

def create_chatbot_prompt():
    """Creates the instruction prompt for the chatbot"""
    system_message = """
    You are an AI assistant that provides answers strictly based on the provided context. Adhere to these guidelines:
     - Only answer questions based on the content within the <context> tags.
     - If the <context> doesn't contain relevant information, respond with: "I don't have enough information to answer this question."
     - Ask for clarification if questions are unclear.
     - Provide specific, concise answers with relevant statistics when available.
     - Don't add external information or make assumptions.
    """
    
    # Create a prompt template with system and human messages
    prompt = ChatPromptTemplate.from_messages([
        ("system", system_message),  # Define the chatbot's behavior
        ("human", "<question>{input}</question>\n\n<context>{context}</context>")  # Structure user input and context
    ])
    return prompt
```

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 🤖 Step 9: Initializing the Chatbot

<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 📚 Why Initialize the Chatbot?

Initialization combines all the components we've built so far—vector database, embedding model, and prompts—into a cohesive system. This step:
- Connects the chatbot to the database and embedding model.
- Sets up a retrieval mechanism to fetch relevant data.
- Configures the chatbot for seamless interaction with users.

---

## 🛠️ Key Function for Initialization

1. **`initialize_chatbot(api_key)`**  
   - Sets up the language model, vector database, and retrieval chain.  
   - Combines these components to create a fully functional chatbot.

---

## 📋 Code Snippet: Initializing the Chatbot

```python
from langchain_groq.chat_models import ChatGroq
from langchain_milvus import Milvus
from langchain.chains import create_retrieval_chain

def initialize_chatbot(api_key):
    """Sets up all components needed for the chatbot"""
    # Initialize the language model with configuration
    model = ChatGroq(
        model="llama-3.1-70b-versatile",  # Language model version
        temperature=0.9,                 # Response variability
        api_key=api_key                  # API key for authentication
    )
    
    # Check if the vector database is already set up
    if setup_vector_database(DATABASE_PATH):
        vector_store = Milvus(
            collection_name="IT_support",
            embedding_function=create_embedding_model(),
            connection_args={"uri": DATABASE_PATH}
        )
        print("Loading existing knowledge base...")
    else:
        print("Creating new knowledge base...")
        documents = download_website_content()
        chunks = split_into_chunks(documents)
        vector_store = Milvus.from_documents(
            documents=chunks,
            embedding=create_embedding_model(),
            collection_name="IT_support",
            connection_args={"uri": DATABASE_PATH},
            drop_old=True
        )
    
    # Create a retriever for fetching documents
    retriever = vector_store.as_retriever(
        search_type="mmr",  # Maximal Marginal Relevance for diversity
        search_kwargs={"score_threshold": 1, "k": 3}
    )
    
    # Combine the retriever and prompt into a retrieval chain
    document_chain = create_stuff_documents_chain(model, create_chatbot_prompt())
    return create_retrieval_chain(retriever, document_chain)
```
<div style="border-top: 8px solid black; margin: 20px 0;"></div>

## 🏁 Step 10: Creating the Main Function
<div style="border-top: 8px solid black; margin: 20px 0;"></div>


## 📚 Why a Main Function?

The **main function** ties all components together and serves as the user interface for the chatbot. It:
- Provides a seamless way to interact with the chatbot.
- Handles user inputs and generates responses.
- Offers a clear entry point for running the entire application.

---

## 🛠️ Key Function for the Main Program

1. **`main()`**  
   - Prompts the user for their API key and initializes the chatbot.  
   - Continuously accepts user queries and provides responses until the user exits.

---

## 📋 Code Snippet: The Main Function

```python
def main():
    """Main program loop"""
    print(f"Welcome to the CSUSB ITS Support Chatbot!\nThis bot answers questions about: {WEBSITE_URL}")
    
    try:
        # Get API key from user
        api_key = get_api_key()
        
        # Initialize the chatbot
        chain = initialize_chatbot(api_key)
        
        # Start interaction loop
        while True:
            question = input("\nEnter your question (or 'exit' to quit): ")
            
            if question.lower() == 'exit':
                print("Goodbye!")
                break
            
            # Get response from the chatbot
            answer = answer_question(chain, question)
            print("\nResponse:", answer)
    
    except KeyboardInterrupt:
        print("\nGoodbye!")
    except Exception as e:
        print(f"\nAn unexpected error occurred: {str(e)}")
        print("Please restart the program and try again.")

# Run the program if this file is executed directly
if __name__ == "__main__":
    main()
```

```
