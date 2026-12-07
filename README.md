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
      
