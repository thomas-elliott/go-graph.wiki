## Data
The data is taken from a WikiVoyage dump at https://dumps.wikimedia.org/enwikivoyage from July 01, 2026.
The entire dataset is a bit too large to host (and when loading in memory can be pretty slow), so I’ve only put in a working sample here, but if I can easily find a way to share the full dataset, embeddings and LiteRAG transformations, I’ll share it. Reach out if you want me to just directly share what I have.
The sample has a separate licence file in that folder as the dataset is CC BY-SA 4.0 - anything that uses the dataset, even transformed, needs that licence.

## Transformations
Destinations, Points of Interest and chunks are all nodes. Chunks are the article sections, they’re linked to parent document by `has_chunk` edges and linked to each other through `next_chunk` edges.
Edges come from Wikivoyage the HTML semantics of the data, if it is part of a page, or linked.
The full dataset is 699,453 nodes and 1,336,763 edges.

## Embeddings
The embedding model is [ibm-granite/granite-embedding-311m-multilingual-r2](https://huggingface.co/ibm-granite/granite-embedding-311m-multilingual-r2). It uses the max 768 dimensions but it has Matryoshka support for reducing the embedding size. There is support for any embedding model that uses the OpenAI v1 API shape, I used granite because I have a hosted TEI container running it in my homelab, and it works well on CPU.
The database keeps a stored cache for the embeddings, because the full run on CPU was about 15 hours.
