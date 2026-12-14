# RAG-chatbot
!["Simple RAG"](simple-rag.png)

## RAG Enhancement Techniques ##
### Query Enhancement ###
Modifying and manupulating the query process of RAG input to better express or process the query intent.
1. Creating Hypothetical Questions
	- In finding top k relevant items, sometimes query wording is different than saved document chunks which misses relevant documents while retreieving relevant docs. For that reason, we create hypothetical questions about a particular doc chunk and link these questions to chunks. Now when real user send a query, we match query to question and return the relevant chunk to LLM. 
2.  Hypothetical Document Embeddings
	- In response to query, a hypothetical document is generated which might not be factually correct but used to find similar chunk in original vector db, after similar chunks are returned, they are sent to LLM along with query to get a response.
3.  Sub-Queries
	- Divide complex queries into smaller queries like "What are the differences between Kubernetes and managed Kubernetes". An LLM can break queries into two parts like "What is Kubernetes" and "What is managed Kubernetes". Then relevant chunks can be passed to LLM to get final answer.
4.  Stepback Prompts
	- When there is a quite complex query, we give stepback question i.e. "Can I store 10 billion records in Postgre". The stepback question can be like "What is the dataset limit that Postgre can handle". Get the relevant chunks of stepback question and feed it to LLM to get final answer.
      
### Indexing Enhancement ###
1. Merging Document Chunks Automatically
	- When building an index, we employ two granularity levels: child chunks and their parent chunks. If in retrieval, we find n number of child chunks in top k chunks, we send parent chunk instead to LLM.
2. Constructing Hierarchical Indices
	- In this there are two steps, one is summary chunks and other one document chunks. First, we find relevants summaries and then we select relevant document chunks of those summaries which will be fed to LLM to generate answer.
3. Hybrid Retrieval and Reranking
	- In this method, two or more retrieval methods are used and combined result is reranked. After that top k chunks are sent to LLM to generate answer. (BM25 and vector similarity retrieval)

### Retriever Enhancement ###
1. Sentence Window Retrieval
	- In this method, we take relevant chunk and also taking nearby relevant chunks to provide a wider window to LLM so that model can get broader context and minimize information loss.
2. Meta Data Filtering
	- In this method, we first get relevant chunks and then filter by metadata i.e. if financial reports are there spanning multiple years, we filter for relevant year before passing to LLM. 

### Generator Enhancement ###
1. Compressing the LLM Prompt
	- The noise information in retrieved document chunks can impact accuracy. So compress the irrelevant details and emphasize the key paragraphs.
2. Adjusting the Chunk Order in the prompt
	- Researchers found that chunks on middle is overlooked by LLM so put low confidence chunks in the middle and high confidence on both ends. 

### RAG Pipeline Enhancement ###
1. Self-reflection
	- The retrieved chunks might be ambiguious so we conduct reflection using Natural Language Inference or web search. 
2. Query Routing with an Agent
	- Sometimes, we don't need any retrieval to answer the query, for that we use an agent to route the query directly to LLM.

## Chunking Strategy ##
https://community.databricks.com/t5/technical-blog/the-ultimate-guide-to-chunking-strategies-for-rag-applications/ba-p/113089

Why Chunking matters
- Context window
- Improved retrieval efficiency
- Computational optimization
- Enhanced relevance

## RAG for HR Policy ##
Added a simple HR policy RAG for different types of queries. 

