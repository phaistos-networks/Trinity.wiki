Trinity is a modern C++ information-retrieval library for building queries, indexing documents and other content, running queries and scoring documents matching them. It facilitates the development of search engines and other systems and applications that depend on that functionality, and has been designed with `simplicity, performance, modularity, extensibility, and elegance` in mind. 

This is the initial release and as such, new features and API extensions may come in later releases. It has been under development for 2 weeks, and will be updated frequently with improvements, enhancements and fixes to any potential issues reported.

It's named after [Trinity in the Matrix movies](https://en.wikipedia.org/wiki/Trinity_(The_Matrix)), and it's also about the Trinity of (query, index, search) that are the core functions supported by the library.

---

Trinity makes it easy to index documents and access all documents that match a query. It solves the **recall** problem and everything else about it, and it gives you all the information you would need in your score/ranking function to compute a score for each matched document (**precision**). 

You can ask very elaborate, intricate questions(queries) and Trinity will make sure that it will return all documents matching it as fast as possible. 

The effectiveness of a search engine is a function of precision/recall. With Trinity, a query can be very complex(or maybe as simple as one word/token long). It is up to you to ask the right question, that is, construct the right queries. It is also up to you to compute a rank/score for each document. 

So, having solved all the low-level problems with Trinity, your job is to build the right queries(e.g construct queries, or rewrite input queries), and come up with a great score function -- although depending on your application, you may not even want to score any document, only access some or all matched documents.

The final score of a matched document should depend on the Trinity match score, and potentially multiple other scores that may be specific to the document, the user (personalisation) and other contexts. You should build a model where all dynamic and static information about the query and the documents and other state is taken into account.