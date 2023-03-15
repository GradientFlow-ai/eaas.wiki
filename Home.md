Welcome to the eaas wiki!

Here are some notes on embeddings.

## Basic definition

Training a model (making an AI) means teaching it to do something: tell the difference between a dog and a cat, or tell a joke the way Bill Clinton would. Before the AI can do something in the world, it has to learn what the world looks like. What's a dog, what's a cat, who's Bill Clinton?

"What the world looks like" is an embedding, and we save it and reuse it.

Under the hood, an embedding is a very large array of very large arrays of lots of numbers. `[[0.123, 0.345, 0.567....], ...]` aka a vector or tensor.

We use the embedding to teach our models to do something else, or to train new models. And there is a really cool and completely different way to use embeddings - we use them to search stuff.

Usually if you want to search (for instance) all your company's documents, you have to do full-text search, or else you enter them into a database by categories, basically you tag them, right? If you think of an embedding as a point in multi-dimensional space, you can search for similar documents by finding points close in space.

That is a nifty new way to search unstructured data. In fact a lesser-known technique is to turn structured data (csv files, databases-type stuff) into an embedding and search it that way.

And embeddings enable **semantic search**, where you take the vector for `king` and subtract the vector for `man` and the nearest embedding to that result will be the one for `queen`.

## Embeddings as a Service

Obviously building a pipeline to turn documents into embeddings and search them is not what most devs want to do. The more stuff we manage for other people, the better.

This whole idea is in the MLOps or "ML infra" category of business, basically. There's a gold rush for AI and this is picks for the gold miners. Also, view this project as a way to learn more about what people want and where the market is going.

## Our Work

Fortunately there are prebuilt algorithms, APIs, and database for interacting with embeddings. So even though most devs don't want to mess with this stuff, in fact it's well within our skillset and does not require machine learning knowledge.