# RAG Concepts - My Notes

## What is RAG?

Retrieval-Augmented Generation = Retrieval + Generation

**Problem it solves:**
- LLMs have knowledge cutoff dates
- LLMs can hallucinate facts
- Can't access private/current data

**Solution:**
1. Retrieve relevant documents from knowledge base
2. Pass documents as context to LLM
3. LLM generates response based on retrieved context

## Key Components

### 1. Retrieval
- Convert documents to embeddings (vectors)
- Store in vector database
- Query also converted to embedding
- Find similar documents (cosine similarity)
- Rank by relevance

### 2. Generation
- Retrieved docs + user query → LLM
- LLM uses context to generate accurate response
- Can cite sources

## My Understanding from Building Retrieval System

From my developer-profile-search project:
- Built semantic matching (retrieval)
- Implemented relevance scoring (ranking)
- Achieved 85% accuracy

Next: Add vector embeddings + LLM generation to make it full RAG!
