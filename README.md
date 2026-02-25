#  RAG System Implementation with Pinecone and OpenAI

This repository contains a complete **RAG (Retrieval-Augmented Generation) system implementation** using Pinecone as vector database, OpenAI for embeddings and LLM, and LangChain framework. This project demonstrates practical application of RAG concepts through an interactive Jupyter Notebook.

![RAG Architecture](https://img.shields.io/badge/RAG-Retrieval--Augmented--Generation-blue) ![Pinecone](https://img.shields.io/badge/Pinecone-Vector--Database-green) ![OpenAI](https://img.shields.io/badge/OpenAI-LLM-orange)

##  Table of Contents

- [Project Overview](#-project-overview)
- [Technical Implementation](#-technical-implementation)  
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Main Implementation Notebook](#-main-implementation-notebook)
- [Project Structure](#-project-structure)
- [RAG Architecture](#-rag-architecture)
- [Troubleshooting](#-troubleshooting)

##  Project Overview

This project provides a **complete RAG (Retrieval-Augmented Generation) system implementation** built from scratch. The implementation demonstrates practical application of AI and vector database technologies.

###  What is RAG?

RAG is a technique that enhances language model responses by retrieving relevant information from a knowledge base before generation. This approach allows the model to provide more accurate, up-to-date, and contextually relevant answers.

###  Implementation Features:

- **Complete Implementation**: Interactive Jupyter Notebook with executable code
- **Full RAG System**: End-to-end implementation from setup to deployment  
- **Production Ready**: Industry-standard tools (Pinecone, OpenAI, LangChain)
- **Technical Documentation**: Detailed implementation explanations and diagrams
- **Real Examples**: Working AI/ML knowledge base implementation

##  Technical Implementation

This implementation demonstrates:

###  **RAG Fundamentals**
 Retrieval-augmented generation architecture implementation  
 Complete RAG vs plain LLMs comparison analysis  
 Vector similarity and semantic search implementation  

###  **Technical Components**
 Pinecone vector database setup and configuration  
 OpenAI text-embedding-ada-002 embeddings generation  
 Document processing and chunking for optimal retrieval  
 End-to-end RAG pipeline implementation with LangChain  

###  **Production Features**
 Performance analysis and optimization implementation  
 Error handling and system robustness  
 Scaling considerations for large document collections  
 Integration patterns for real applications

##  Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   User Query    │───▶│   Embedding     │───▶│   Pinecone      │
└─────────────────┘    │   (OpenAI)      │    │  Vector DB      │
                       └─────────────────┘    └─────────────────┘
                                                        │
                                                        ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Generated     │◀───│   LLM Query     │◀───│   Retrieved     │
│   Response      │    │   (OpenAI GPT)  │    │   Documents     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Component Details:

1. **Document Ingestion**: 
   - Text chunking with configurable size and overlap
   - Multiple file format support (TXT, PDF)
   - Metadata extraction and storage

2. **Vector Storage**: 
   - Pinecone serverless vector database
   - OpenAI text-embedding-ada-002 for embeddings
   - Cosine similarity for retrieval

3. **Retrieval System**: 
   - Semantic similarity search
   - Configurable number of retrieved documents
   - Context-aware retrieval with metadata filtering

4. **Generation Pipeline**: 
   - Custom prompt templates
   - OpenAI GPT-3.5-turbo for response generation
   - Source attribution and transparency

##  Prerequisites

- Python 3.8 or higher
- OpenAI API key with sufficient credits
- Pinecone account and API key
- Internet connection for API calls

### External Dependencies

- **Pinecone Account**: [Sign up here](https://www.pinecone.io/)
- **OpenAI Account**: [Get API key here](https://platform.openai.com/)

##  Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Exael74/TDSE-REPO-2.git
cd TDSE-REPO-2
```

### 2. Create Virtual Environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` file with your API keys:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   PINECONE_API_KEY=your_pinecone_api_key_here
   PINECONE_ENVIRONMENT=your_pinecone_environment
    PINECONE_INDEX_NAME=rag-implementation-index
   ```

##  Main Implementation Notebook

The core implementation is provided through an interactive Jupyter Notebook:

###  [rag_tutorial.ipynb](rag_tutorial.ipynb)

**Launch the implementation:**

```bash
# Start Jupyter Notebook
jupyter notebook rag_tutorial.ipynb

# Or use JupyterLab for enhanced experience
jupyter lab rag_tutorial.ipynb
```

###  Implementation Workflow:

The notebook demonstrates 15 comprehensive sections:

1. **RAG Introduction** - What is RAG and implementation rationale
2. **Environment Setup** - API keys and dependencies configuration
3. **Pinecone Configuration** - Vector database initialization  
4. **Document Processing** - Text loading and chunking implementation
5. **Embeddings Generation** - Converting text to vectors
6. **Vector Storage** - Storing embeddings in Pinecone
7. **Semantic Search** - Similarity retrieval implementation
8. **RAG Pipeline** - Complete system implementation
9. **Interactive Testing** - Working Q&A examples
10. **Performance Analysis** - System efficiency measurement
11. **Advanced Features** - Customization and optimization
12. **Real-world Examples** - Practical applications
13. **Class Implementation** - Production-ready code structure
14. **Technical Concepts** - Key concepts and implementation details
15. **Use Cases** - Advanced applications and next steps

###  Implementation Features:

- **Live Code Execution**: Complete working implementation with immediate results
- **Technical Documentation**: Progress indicators and implementation details
- **Error Handling**: Robust error management with comprehensive solutions
- **Performance Metrics**: Real-time timing and efficiency analysis implementation
- **Source Attribution**: Implementation tracks document sources for responses

##  Project Structure

```
TDSE-REPO-2/
├── rag_tutorial.ipynb         #  Main interactive implementation
├── requirements.txt           #  Python dependencies  
├── .env.example              #  Environment variables template
├── .gitignore                #  Git exclusions
└── README.md                 #  This documentation
```

**Note**: All functionality is integrated into the notebook for complete implementation demonstration and focused technical presentation.

##  RAG Architecture

This implementation demonstrates a complete RAG pipeline:

```
 Documents → 🔪 Chunking →  Embeddings →  Pinecone
                                                     ↓
 User Query →  Embedding →  Similarity Search →  Retrieved Docs
                                                     ↓
 Prompt + Context →  OpenAI GPT →  Enhanced Response
```

###  Technology Stack:

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Vector DB** | Pinecone | Store and search document embeddings |
| **Embeddings** | OpenAI ada-002 | Convert text to numerical vectors |
| **LLM** | GPT-3.5-turbo | Generate contextual responses |
| **Framework** | LangChain | Orchestrate the RAG pipeline |
| **Interface** | Jupyter Notebook | Interactive development environment |

###  Key Benefits:

- **Accurate Responses**: Grounded in your specific knowledge base
- **No Hallucinations**: Answers based on real document content  
- **Scalable**: Handle thousands of documents efficiently
- **Updateable**: Add new knowledge without retraining
- **Transparent**: See exactly which sources inform each answer

##  Implementation Preview

### Sample Execution Results

The notebook provides rich, interactive content:

```python
# Example: Testing semantic search
query = "What is deep learning?"
similar_docs = vectorstore.similarity_search(query, k=3)

for i, doc in enumerate(similar_docs, 1):
    print(f" Document {i}: {doc.metadata['source']}")
    print(f"   Content: {doc.page_content[:150]}...")
```

**Output:**
```
 Document 1: deep_learning_intro.txt
   Content: Deep Learning es un subconjunto del machine learning que utiliza 
   redes neuronales artificiales con múltiples capas...

 Found relevant information about neural networks!
```

### Real RAG Question-Answer

**Question**: "¿Qué frameworks se mencionan para deep learning?"

**RAG Response**: 
> "Según la documentación consultada, los frameworks principales para deep learning son **TensorFlow**, **PyTorch** y **Keras**. Estos frameworks permiten implementar arquitecturas como CNNs para procesamiento de imágenes y RNNs para datos secuenciales."

**Sources**: `deep_learning_intro.txt`, `frameworks_comparison.pdf`

## �️ Troubleshooting

### Common Issues & Solutions

1. **Missing API Keys**
   ```
   Error: Please set OPENAI_API_KEY in the .env file
   ```
   **Solution**: Create `.env` file from `.env.example` and add your actual API keys

2. **Pinecone Connection Error**
   ```
   Error: Failed to setup Pinecone
   ```
   **Solution**: 
   - Verify your Pinecone API key is correct
   - Check that you have available quota in your Pinecone account
   - Ensure internet connectivity

3. **Jupyter Notebook Issues**
   ```
   Kernel error or package not found
   ```
   **Solution**: 
   - Activate your virtual environment before starting Jupyter
   - Install requirements: `pip install -r requirements.txt`
   - Restart kernel: Kernel → Restart

4. **OpenAI Rate Limits**
   ```
   Error: Rate limit exceeded
   ```
   **Solution**: 
   - Wait a few moments and try again
   - Check your OpenAI account usage and billing
   - Consider using smaller text chunks

###  Getting Help

- **Implementation Issues**: Check each notebook cell output for specific errors
- **API Problems**: Verify your API keys and account status
- **Conceptual Questions**: Review the explanatory markdown cells in the notebook

##  Technical Resources

###  **Official Documentation**
- [LangChain RAG Documentation](https://python.langchain.com/docs/rag/) - Reference guide
- [Pinecone Documentation](https://docs.pinecone.io/) - Vector database setup
- [OpenAI API Guide](https://platform.openai.com/docs) - Embeddings and LLMs

###  **Educational Content**
- [Vector Databases Documentation](https://www.pinecone.io/learn/what-is-a-vector-database/) - Technical overview
- [Embeddings Deep Dive](https://platform.openai.com/docs/guides/embeddings) - Understanding text-to-vector conversion
- [RAG Applications](https://blog.langchain.dev/retrieval/) - Real-world use cases

##  Educational Goals

This project is designed for **TDSE (Taller de Desarrollo de Software Externo)** coursework to provide:

###  **Practical Industry Skills**
- Experience with production AI tools (Pinecone, OpenAI, LangChain)
- Understanding of vector databases and semantic search
- Knowledge of RAG architecture and implementation patterns

###  **Educational Outcomes**
- Interactive execution with immediate feedback
- Progressive skill building from basics to advanced topics  
- Real-world problem solving using AI technologies
- Documentation and code organization best practices

---

##  Ready to Execute?

1. **Clone this repository**
2. **Set up your environment** (follow installation steps above)
3. **Configure your API keys** (OpenAI + Pinecone)  
4. **Launch the implementation**: `jupyter notebook rag_tutorial.ipynb`
5. **Follow along step-by-step** and execute each cell

**Need help?** The notebook includes detailed explanations, troubleshooting tips, and comprehensive implementation details!

---

**Author**: [Your Name]  
**Course**: TDSE - Taller de Desarrollo de Software Externo  
**Date**: February 2026  
**Implementation Reference**: [LangChain RAG Documentation](https://python.langchain.com/docs/rag/)

---

###  Implementation Stats

- **Total Execution Time**: 2-4 hours  
- **Difficulty Level**: Intermediate  
- **Code Cells**: 50+ interactive examples
- **Topics Covered**: 16 comprehensive sections  
- **Final Project**: Complete RAG system implementation


