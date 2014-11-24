## Introduction

An indexer is a little client that add/delete pictures on a specific server. The indexer can purge, list images and storages too.

## Index

### Presentation

    Each image must be indexed on a server before appearing in the CBIR results.

### Execute

`./indexer host port image synchrone storage id propertiesKeys propertiesValue`

Example:

`./indexer.sh localhost 1234 http://personalphdenis.appspot.com/images/cbir.png`

`./indexer.sh test 123 http://personalphdenis.appspot.com/images/cbir.png true abc 56 date,path 20141122,cbir.png`