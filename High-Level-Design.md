**Theorem:** <br>
|Theorem|Usage|Details|
|---|---|-----|
|CAP Theorem|i)**C**onsistency<br>ii)**A**vailability<br>iii)**P**artition-Tolerance<br>|Partition-Tolerance is a must and we need to choose between Consistency and Availability<br>**CA** - RDBMS<br> **CP** - BigTable,HBase <br> **AP** - Dynamo, Cassandra, Couch DB|
|Sql/NoSql DB|**Questions to ask:**<br>a)Size of Data right now?<br>b)What rate its expected to grow<br>c)How Data is going to be consumed by sub-system or end users<br>d)Data read-heavy or write-heavy<br>e)Strict consistency or eventual consistency of data<br>f)Durability requirement <br>g)Privacy and regulatory requirements for storing data||
|Cache|Distributed Cache Ex: Redis||
||||

**Availability:**<br>
|Scalability|Reliability|Availability|Robustness|Performance|Extensibility|Resiliency|
|-----------|-----------|------------|----------|-----------|-------------|----------|
|Load Balancer<br>Caches<br>Firewalls<br>CDN(Content Distribution/Delivery Network)<br>|Handle Faults<br>Failures<br>||Ability to maintain operation during crisis|||Ability to return back to normal operation after disruption|


**System Design Interview Tips:**<br>
1)Interview Duration 35-40 mins <br>
2)Communication with interviewer is critical instead application should ask the right questions to interviewer<br>
3)Designing the core functionalities of the system should be suffice instead of designing the entire application<br>
4)Presenting the initial design as rectangular boxes<br>
![HLD](https://user-images.githubusercontent.com/15185122/200143752-66065f01-ccca-4f49-be02-66a2fc0a8e7b.png)<br>
5)Questions to ask include - Number of Users , Number of Queries per second , How frequently the magnitude of the application is going to increase?<br>
6)Design might change frequently as it should be adaptable to trial and error approach.
7)We need to focus on 2 requirements<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)Functional requirements - Main feature of that application<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)Non-Functional requirements - Providing a better Performance of the application<br>
8)Don't write Code in an interview, don't say numbers without any reason,<br> 

**Things to Know:**<br>
1)RPC is used for communication between distributed System<br>
![RPC_Workflow](https://user-images.githubusercontent.com/15185122/200184485-e47c5323-4f39-46af-8813-68cbe368238f.png)<br>
2)Consistency -<br> 
              **Consistency Model 1:** Each replica has same view of data at a given point in time.<br>
              **Consistency Model 2:** Each read request gets the value of recent write<br> 
  **Different types of Consistency:**<br>
![Consistency](https://user-images.githubusercontent.com/15185122/200185135-e764e859-250b-48d3-a74e-5f1206e64cab.png)<br>
  i)Consistency specified in ACID properties is different from Consistency specified in CAP theorem,<br>&nbsp;&nbsp;&nbsp;a) According to ACID properties if a row is deleted then foreign key related rows should also be deleted .Its a physical gurantee<br>&nbsp;&nbsp;&nbsp;b) Whereas in CAP theorem, if a row is added , replicas should also have the rows added.Its only a logical gurantee<br>
  
   

