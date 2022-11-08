**Scalability:**<br>

|Horizontal Scaling|Vertical Scaling|
|------------------|----------------|
|Adding more machines|Increasing the capacity of a particular machine|
|Its easy to add| Limited by the capacity of a single server and also involves downtime during replacement|
|Ex: Cassandra and MongoDB|Ex: Mysql DB|

**Load Balancing:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Its used inorder to evenly distribute traffic across cluster to improve responsiveness and availability of application<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)It performs Health Check and redirects traffic<br>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Applications:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Between User and Webserver<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Between Webserver and Application<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Between Application and DB<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Algorithms used:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Round Robin Method<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Weighted Round Robin Method<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Least Response time Method<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Least Bandwidth Method<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Problem:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Inorder to avoid MainLoadBalancer getting failed , we use SecondaryLoadBalancer to support it and incase if it fails it will take over<br> 


**Caching:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Its present in request layer and it can write to Memory(faster) or to disk(Faster than Writing to DB)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Modes of Writing to Cache:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Write-through Cache:** Write in cache first and write in DB second and respond to the request. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Write-around cache:** Write in DB first and if read is required then write in Cache. but first read will always be a cache-miss and it will always be slow<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Write-back cache:** Write in cache and respond to the request and occasionally write in DB.<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Algorithms used for Invalidating Cache:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)FIFO cache<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)LIFO cache<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Least Recently Used Cache<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)Least Frequently Used cache<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Problems with Caching:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cache miss if Load balancer forwards to a different node, to overcome it we are using global cache and distributed cache.<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ex: CDN for storing static content data<br>

**Partitioning:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1)Horizontal Partitioning(Data Sharding) - Row wise we store in different tables Ex: Based on Zipcode Data is stored in different table <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2)Vertical Partitioning - Column wise we store in different tables Ex: Instagram - Accounts and images are are stored in different machines<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3)Directory based partitioning - Mapping between Tuple key and DB Server(Partitions).Advantage is loosely coupled<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Different kinds of Partitioning:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1)Round Robin Partitioning - Uniform Distribution<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2)Key-Value based partitioning - Hashing based distribution but problem when a  Server is added/deleted<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3)List Partitioning - Each partition is assigned list of values<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4)Composite Partitioning -Combo of List & Hash Partitioning<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Problems on Data Partitioning:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1)Joins and DeNormalization - Partitioned tables will be present in different DB servers, so joining tables is inefficient ,so it should be denormalized <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2)Referential Integrity - Foreign Key support is not provided , it should be taken care by application <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3)Rebalancing - As load might not be uniform , we might need to create more DB partitions or rebalance partitions to allocate equal load<br>

**Indexing:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Indexing is used only for searching purpose,so Only searchable columns needs to be indexed.if Number of Writes is more compared to Read operation then indexing is not required as every write operation is slowed.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)It can be applied in scenario where data needs to be searched in a large dataset.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Disadvantages of Indexing: Whenever a write is performed to an table which contains indexed columns, Index needs to be updated as well, which will decrease the performance of the application.<br> 

**Proxy:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Forward Proxy:**<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)It acts as a middle men between client and server to get resources, filtering request, log, transform requests, encrypt, compress and so.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)It combines multiple same data request into 1 access request and sends to server which is called as **Collapsed forwarding**.<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Reverse Proxy:** <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;It hides the information of Server to the client. It also performs the operations such as load balancing, resources, filtering request and so on.<br>

**Redundancy:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Having duplicate copies for safer side<br>
**Replicas**:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Storing those redundant copies is called Replica<br>
**Different Types of NoSql databases:**<br>
i)Key-Value Stores - Ex: Redis<br>
ii)Document databases - Ex: CouchDB<br>
iii)Wide-Column databases - Ex: Cassandra<br>
iv)Graph Database - Ex: Neo4j <br> 

**Differences between Sql Vs Nosql database:**<br>
|Sql|NoSql|
|---|-----|
|All columns specified in schema should be updated|Not mandatory to update all the fields|
|Sql is the query language|Unstructured query language(Unql) is the query language
|Vertical Scaling|Horizontal Scaling|
|Follows ACID properties|Sacrifice ACID properties|

**Advantages of Sql Vs NoSql Databases:**<br>
|Sql|NoSql|
|----|----|
|ACID compliance properties needs to be maintained|It can easily be scaled up|
|If business is growing rapidly and data is structured |Schema of NoSql can be updated dynamically without downtime| 
