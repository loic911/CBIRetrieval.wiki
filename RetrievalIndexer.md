## Introduction

An indexer is a little client that add/delete pictures on a specific server. The indexer can purge, list images and storages too.

## Index

### Presentation

Each image must be indexed on a server before appearing in the CBIR results.

### Execute

    ./indexer host port image synchrone storage id propertiesKeys propertiesValue

Example:

    ./indexer.sh localhost 1234 http://personalphdenis.appspot.com/images/cbir.png

    ./indexer.sh test 123 http://personalphdenis.appspot.com/images/cbir.png true abc 56 date,path 20141122,cbir.png

### Parameters/Config

dog | bird | cat
----|------|----
foo | foo  | foo
bar | bar  | bar
baz | baz  | baz

index | name | description | type
----|------|----|----
0 | Host  | A RetrievalServer host | String
1 | Port  | A RetrievalServer port | String
2 | Picture URI  | An image URI (File or URL) | Long
3 | Synchrone (Optional)  | If false, indexer just add the image on the index queue. Otherwise, the indexer will wait until the server index the image. | Boolean
4 | Storage name (Optional)   | The storage name. Use '###EQUITABLY###' to index image on a random storage. If you create N storage, its better to have storage with more or less the same size. | String
5 | Picture id (Optional)   | The image will be indexed with this id. An id must be unique for a server. | Long
6 | Picture properties keys (Optional)   | A list of properties keys (comma sep)
e.g.: ' name,date,path' | String
7 | Picture properties values (Optional)   | A list of properties value (comma sep)
e.g.: ' 123,test,2014/10/31,/home/myself/mypicture.png' | String

