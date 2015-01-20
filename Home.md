Welcome to the CBIRetrieval wiki!

    bin/server.sh config/ConfigServer.prop 1234

    bin/indexer.sh localhost 1234 images/1.jpg sync 1 1
    bin/indexer.sh localhost 1234 images/2.jpg sync 1 2
    bin/indexer.sh localhost 1234 images/3.jpg sync 1 3
    bin/indexer.sh localhost 1234 images/4.jpg sync 1 4
    bin/indexer.sh localhost 1234 images/5.jpg sync 1 5

    bin/client.sh config/ConfigClient.prop localhost:1234 images/1.jpg 3
