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
