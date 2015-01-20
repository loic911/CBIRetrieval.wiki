Welcome to the CBIRetrieval wiki!

Wikipedia:
> **Content-based image retrieval (CBIR)**, also known as query by image content (QBIC) and content-based visual information retrieval (CBVIR) is the application of computer vision techniques to the **image retrieval problem**, that is, the problem of **searching for digital images in large databases**. Content-based image retrieval is opposed to traditional concept-based approaches (see Concept based image indexing).
"Content-based" means that the s**earch analyzes the contents of the image rather than the metadata such as keywords, tags, or descriptions associated with the image**. The term "content" in this context might refer to **colors, shapes, textures, or any other information that can be derived from the image itself**. 
![Schema](http://loic911.github.io/retrieval/images/PRESENT.jpg)

Quickstart:

    bin/server.sh config/ConfigServer.prop 1234

    bin/indexer.sh localhost 1234 images/1.jpg sync 1 1
    bin/indexer.sh localhost 1234 images/2.jpg sync 1 2
    bin/indexer.sh localhost 1234 images/3.jpg sync 1 3
    bin/indexer.sh localhost 1234 images/4.jpg sync 1 4
    bin/indexer.sh localhost 1234 images/5.jpg sync 1 5

    bin/client.sh config/ConfigClient.prop localhost:1234 images/1.jpg 3