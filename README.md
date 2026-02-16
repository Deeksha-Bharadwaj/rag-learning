# RAG Learning Journey

Personal repository documenting my exploration of Retrieval-Augmented Generation systems and related technologies.

## Overview

RAG (Retrieval-Augmented Generation) combines information retrieval with language generation. I'm studying this architecture to understand how to build production AI systems that can access and use external knowledge.

## What I'm Learning

### RAG Architecture
- **Retrieval Component**: Semantic search using vector embeddings
- **Generation Component**: LLM synthesizes retrieved information
- **Why RAG?**: Reduces hallucinations, provides citations, uses current information

### Technologies Exploring
- **Vector Databases**: Pinecone, Chroma, FAISS
- **Embedding Models**: Sentence-BERT, OpenAI embeddings
- **Orchestration**: LangChain framework
- **LLMs**: Understanding prompt engineering for RAG

## My Current Understanding

From my developer-profile-search project, I've already built the **retrieval** component:
- Semantic search (fuzzy matching)
- Relevance scoring and ranking
- Multi-factor retrieval algorithm

Next, I'm learning how to enhance this with:
1. Vector embeddings for deeper semantic understanding
2. Vector databases for efficient similarity search at scale
3. LangChain for orchestrating retrieval + generation pipeline
4. Prompt engineering for context-aware generation

## Connection to My Work

My [developer-profile-search](https://github.com/Deeksha-Bharadwaj/developer-profile-search) project demonstrates retrieval systems:
- Processes queries semantically (not just keywords)
- Ranks results by relevance
- Achieves 85% matching accuracy

This is the "R" in RAG - I'm now learning to add the "G" (generation) component.

## Learning Resources

- LangChain Documentation
- Pinecone RAG Tutorials
- OpenAI RAG Best Practices
- Research papers on retrieval-augmented generation
- Vector database comparison studies

## Next Steps

- [ ] Experiment with Sentence-BERT embeddings
- [ ] Compare vector databases (Pinecone vs Chroma vs FAISS)
- [ ] Build simple RAG demo with LangChain
- [ ] Understand production RAG deployment patterns

## Status

🚧 **Active Learning** - This is a living repository documenting my journey into RAG systems.

---

*Started: February 2026*  
*Related Work: [Developer Profile Search Engine](https://github.com/Deeksha-Bharadwaj/developer-profile-search)*
