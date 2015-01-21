# Redis

By default, the retrieval database is store in memory (Java hashmap).
For a production env, you can use Redis (key-value database in memory, with sync on disk for recovery)
    
    # Start 1 server on port 1234
    bin/redis/run_redis.sh &
    bin/server.sh config/ConfigServer.prop 1234 REDIS &

    # Index image 1,2,3,4,5,6.jpg on this server
    bin/indexer.sh localhost 1234 images/1.jpg sync 1 1
    bin/indexer.sh localhost 1234 images/2.jpg sync 1 2
    bin/indexer.sh localhost 1234 images/3.jpg sync 1 3
    bin/indexer.sh localhost 1234 images/4.jpg sync 1 4
    bin/indexer.sh localhost 1234 images/5.jpg sync 1 5

    # Search for similar images based on image 1.jpg (ask max 3 images)
    bin/client.sh config/ConfigClient.prop localhost:1234 images/1.jpg 3
