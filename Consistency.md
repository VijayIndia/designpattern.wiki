Consistency -<br> 
  i)Consistency specified in ACID properties is different from Consistency specified in CAP theorem,<br>&nbsp;&nbsp;&nbsp;a) According to ACID properties if a row is deleted then foreign key related rows should also be deleted .Its a physical gurantee<br>&nbsp;&nbsp;&nbsp;b) Whereas in CAP theorem, if a row is added , replicas should also have the rows added.Its only a logical gurantee<br>
              **Consistency Model 1:** Each replica has same view of data at a given point in time.<br>
              **Consistency Model 2:** Each read request gets the value of recent write<br> 
  **Different types of Consistency:**<br>
![Consistency](https://user-images.githubusercontent.com/15185122/200185135-e764e859-250b-48d3-a74e-5f1206e64cab.png)<br>

|Requirements|Eventual Consistency |Casual Consistency|Sequential Consistency(Unclear -TBD)|Strict Consistency|
|---|---------------------|------------------|----------|--------------------|
|Functionality|All replicas will return the same value (but not the latest value)<br> The latest value will be updated pretty soon |i)Operations are divided into **Dependent & Independent** Operations<br>ii)Dependent Operations(Casually related operations) where 1 operation is dependent on other operation the order of execution is preserved <br>Ex: b=x+5 ,so Write(x),then read(x),then add(5),then write(b) in this way order of execution is preserved <br>iii)For Independent Operations where no relation between operations the order of execution is not preserved<br> |Updated in the advantages & disadvantages section|
|Applicable to|i)Doesn't have Strict Ordering requirements<br>ii)Doesn't require to return Latest write|i)When dependent operations need to maintain order but not for Unrelated operations|Preseving the order specified by client program||
|Advantages|High availability|Maintains order for dependent operations|Maintains order of all kind of operations|i)Read operations always contains latest value<br>ii)They provide Stronger assurance|
|Disadvantages|||i)Writes won't be able to read instantaneously<br>ii)Also order of writes won't be ensured|i)Acknowledgement of writes is not sent until all replicas are updated<br>ii) Its highly Unavailable but Quorum based replication**** helps to increase availability<br>iii)They have worst performance |
|Example|Ex: Cassandra DB|Ex: In Commenting System - Facebook comments, It replies to comment  |Ex: Order of Facebook Posts which can be in any order , but a single persons post should appear in the order created|Ex: Changing Password|

   There are still different kinds of Consistencies which is not discussed