
RAG Pattern | Description
------------ ------------
Simple RAG | The foundational 'Hello World' approach: retrieve relevant chunks and pass them to an LLM for generation (07:04).

RAG with Memory | Enhances simple RAG by incorporating a conversation history layer (07:15).

Branched RAG | Decomposes a complex query into sub-questions, performs parallel retrievals, and synthesizes the final answer (07:19).

Hybrid | Uses the LLM to generate a 'hypothetical answer' first, which is then embedded to improve retrieval accuracy (07:38).

Adaptive RAG | Uses a routing layer to decide if a query even requires retrieval (e.g., skipping search for simple queries like '2+2') (08:19).

Corrective RAG | Implements a 'quality gate' post-retrieval; if chunks are irrelevant, the system reformulates the query or triggers a web search 
(08:44).
Self-RAG | The LLM generates 'reflection tokens' to critique its own reasoning and the relevance of retrieved context in real-time (09:12).

Agentic RAG | Uses an LLM as an orchestrator to autonomously decide between searching, calling APIs, or running code until the answer is sufficient 
(09:46).
Multimodal RAG | Extends support to images, charts, and tables by generating text descriptions at ingestion to allow for multi-type retrieval (10:24).

Graph RAG | Builds a knowledge graph to map entities and relationships, enabling the system to understand complex connections across documents (10:58).

