The local search feature allows you to search a local collection of documents on your computer. It works by embedding those documents using a language model and indexing them into a vector database, where they can easily be searched by the LDR tool.

![Local search diagram](https://github.com/LearningCircuit/local-deep-research/blob/main/docs/images/Local%20Search.png)

# Configuring Local Search

1. Go to the settings tab in the web interface.
1. Type "local" into the search bar at the top to filter the settings.
1. Scroll down past the "Local All" settings. These should not need to be changed from their defaults. Below, you should see sections for three different default local collections. "Personal Notes", "Project Docs", and "Research Papers". Eventually, we want to support adding your own collections, but for now, you should modify one of these.
1. For the collection you want to modify, find the "Paths" setting. Edit it to point to the directories where your documents are stored.

![Local collections path setting](https://github.com/LearningCircuit/local-deep-research/blob/main/docs/images/local_search_paths.png)

## Changing the Embedding Model

By default, LDR uses embeddings from `SentenceTransformers`. This will work okay in most cases, but the CPU-based embedding is slow and the quality is not extremely high. If you have an embedding model pulled in Ollama that you would like to use instead, you can configure that here.

1. Find the setting for "Embedding Model Type". Set this to "Ollama".
1. Find the setting for "Embedding Model". Enter the name of the embedding model you want to use in Ollama

![Local collection embedding model](https://github.com/LearningCircuit/local-deep-research/blob/main/docs/images/local_search_embedding_model_type.png)

# Running Local Search

To run local search, set the search engine to "Local Documents" when performing a search. Additionally, by default, the "Auto" search engine will consider local collections as well.

Note that the first invocation of local search can take a significant amount of time, as LDR has to embed and index all the documents in the collection. LDR will attempt to avoid re-indexing on subsequent invocations, but will do so if you change the settings for the collection. It will also automatically re-index new documents that you add to the collection.