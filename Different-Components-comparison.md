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

**Checksum:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CheckSum - To maintain Data Integrity we use Checkum <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)During Storage , We calculate & store Checksum along with data <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)During client retrieval, we retrieve the checksum and calculation of retrieved data ,if it doesn't match then we ignore this and we fetch from other replicas<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Ex: Checksum calculations are MD5,SHA-1,SHA-256,SHA-512<br>

<br>**Quorum:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Minimum no of servers on which a distributed operation needs to be performed<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**(N/2+1)** is the minimum number of nodes (i.e more than half of the nodes)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**R+W>N** is a very good quorum level as in a total of 3 nodes, 2 write nodes and 2 read nodes are present then 2+2>3 which is good level<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For N=3,W=3,R=1 - Durable but if a server is down or so then all writes will fail (Slow Write, Fast Read)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For N=3,W=1,R=3 - This is not durable as data might be inconsistent(Fast write, Slow Read)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The best formula is **1<R<W<N** because reads should be faster than writes as reads are more frequent than writes<br>
**Leader and Follower:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Quorum has a disadvantage of low availability as half of the number of instances should be up and running. So there is this option Leader<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Leader will be a single point of contact to replicate the data to Followers<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Followers will perform the write which is dictated by Leader<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If Leader fails, then a new Leader will be replaced<br> 
**Consistent Hashing:**<br>
i)Its used inorder to allocate Data replication & Data Partitioning efficiently<br>
ii)It helps to avoid remapping the keys when a server is added/removed<br>
iii)It stores data in the form of ring. Each node in the ring is assigned a range of data.<br> 
![ConsistentHashing](https://user-images.githubusercontent.com/15185122/200581610-72cfc657-a013-4687-be05-f4d8aab35058.png)
Start of the range is called **Token**<br>
Range Start:Token<br>
Range End:NextTokenValue-1<br>
Example:<br>
![Hash](https://user-images.githubusercontent.com/15185122/200583826-342017c3-f05a-4a42-a4d7-99bdd3d3c535.png)<br>
So because of this,only when a new node is added , only the nearby ranges gets affected and they share their data<br>
When a node is deleted, then the nearby node should take care of all the traffic<br>
Problem with this approach is uneven load is maintained in some nodes<br> 
![Vnodes](https://user-images.githubusercontent.com/15185122/200586201-367b89ed-9b91-49f9-9ca1-c1ed40f3bbf8.png)<br>
It first copies to first node and then replicates data in the clockwise to the replica<br>
**Advantages:**<br>
i)Its easy to rebalance when a server is added or removed, vnodes are reassigned<br>
ii)Its heterogenous where 1 server can have more load and other can have less load<br>
iii)Vnodes are smaller ranges,so we can minimize the hotspots staying in 1 server<br>
