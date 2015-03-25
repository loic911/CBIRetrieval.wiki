## Retrieval server

A retrieval server is the main part of the system. 
The server has some storage (virtual space) where image can be indexed.
A CBIR retrieval search can be made on a server.

### Execute

    ./server configServerFilePath port storeName

    ./server ConfigServer.prop 1234 MEMORY

StoreName (optional) can be MEMORY or REDIS. By default, it takes the value from the ConfigServer.prop file STORENAME

### Storage

A storage is a virtual space on the server. You can store all images inside a single storage but its not a perfect solution. The storage concept allows you to:

* You can filter search by storage: If you have storages “a”, “b” and “c” , you can perform search requests only on storages “a” and “c”. Less data for the search computation so better performance. This is usefull if your images dataset may be split thanks specific criteria.
* You can split your dataset: When you perform a search request, there will be as many threads as storages. When you add an image, there will be one thread for each storage. This means that if you perform a lot of search on all storages, its better to have N storages where N is the number of Core available in the server.


### Parameters/Config

Check the ConfigServer.prop file

	#######################################################
	###
	### Information about quality / speedup
	###
	#######################################################

	# Number of patch (N) for index request picture
	# HIGHT = better quality, bad perf
	NUMBEROFPATCH=1000

	# Number of test vector (T), max 50
	# HIGHT = better quality, bad perf
	NUMBEROFTV=5

	# Resize method use (influence performance): 1=BILL/Graphics2D, 2=PPV/Graphics2D, 3=BILL/AffineTransformOp et 4=PPV/AffineTransformOp
	RESIZEMETHOD=3

	# Maximum NBT for a visual word (0 = no max). Avoid very big entry with all pictures
	INDEXCOMPRESSTHRESHOLD=0

	# Maximum percentage (between 0 and 1) of a word from a picture (0 = no max). Avoid too homogenous pictures
	MAXPERCTENTAGESIMILARWORD=0

	#######################################################
	###
	### Information about tests vectors and patch build
	### Note: Must be the same as central server and other servers config
	###
	#######################################################

	# Path to the tests vectors
	VECTORPATH=testsvectors/

	# Size of patch generation (width)
	SIZEOFPATCHRESIZEWIDTH=16

	# Size of patch generation (height)
	SIZEOFPATCHRESIZEHEIGHT=16

	#######################################################
	###
	### Information about security
	###
	#######################################################

	# Max similar pictures for a request
	KMAX=9999999

	# Max search request at the same time
	SEARCHMAX=9999999

	# Size of index queue
	SIZEOFINDEXQUEUE=1000000

	#######################################################
	###
	### Information about database
	###
	#######################################################

	# Store name: MEMORY, REDIS, NESSDB, BDB, ...
	STORENAME=REDIS

	# Path of index files
	INDEXPATH=index/

	# Structure type of value (hashmap=0,treemap=1)
	STRUCTYPE = 0

	# Default start size for hashmap map with a visual word  (only effect if STRUCTYPE=0)
	HASHMAPSTARTSIZE=32

	# Force sync database on disk avec each index images (only effect with some DB: Redis, BDB,...)
	SYNCAFTERIMAGE=TRUE

	##################
	###
	### MEMORY
	###
	##################

	# Start size for only-memory index (only effect if STORENAME=MEMORY)
	MEMORYSTARTSIZE = 4096

	##################
	###
	### KYOTO CABINET
	###
	##################

	# apox -> tune_alignment : default 3 (8 = 1 << 3). DB is build and not updated (0), else more
	KYOTOAPOX=6

	# bnum -> tune_buckets : number of bucket (number eof entry * 2)
	KYOTOBNUM=1M

	# dfunit -> tune_defrag : defrag after x update (default 8): more = quick, less = heavy space
	KYOTODFUNIT=100 

	# Cache DB for main index
	KYOTOCACHEMAININDEX=512M

	# Cache DB for metadata index
	KYOTOCACHEMETADATA=40M

	# Cache DB for compress index
	KYOTOCACHECOMPRESS=50M

	##################
	###
	### REDIS
	###
	##################

	#DATABASES (redis.conf) must be equal to (S*T*1)+(S*3)+(S*T*1)

	# Redis host adress
	REDISHOST=localhost

	# Redis host port
	REDISPORT=6368
