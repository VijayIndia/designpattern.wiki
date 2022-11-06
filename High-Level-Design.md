**Theorem:** <br>
|Theorem|Usage|Details|
|---|---|-----|
|CAP Theorem|i)**C**onsistency<br>ii)**A**vailability<br>iii)**P**artition-Tolerance<br>|Partition-Tolerance is a must and we need to choose between Consistency and Availability<br>**CA** - RDBMS<br> **CP** - BigTable,HBase <br> **AP** - Dynamo, Cassandra, Couch DB|
|Sql/NoSql DB|i)Based on the Read load and Write load we need to choose between relational or non-relational DB<br>ii)Index columns which are in used in where condition to improve speed||
|Cache|Distributed Cache Ex: Redis||
||||

**Availability:**<br>
|Scalability|Reliability|Availability|Robustness|Performance|Extensibility|Resiliency|
|-----------|-----------|------------|----------|-----------|-------------|----------|
||||Ability to maintain operation during crisis|||Ability to return back to normal operation after disruption|


**System Design Interview Tips:**<br>
1)Interview Duration 35-40 mins <br>
2)Communication with interviewer is critical instead application should ask the right questions to interviewer<br>
3)Designing the core functionalities of the system should be suffice instead of designing the entire application<br>
4)Presenting the initial design as rectangular boxes<br>
![HLD](https://user-images.githubusercontent.com/15185122/200143752-66065f01-ccca-4f49-be02-66a2fc0a8e7b.png)<br>
5)Questions to ask include - Number of Users , Number of Queries per second , How frequently the magnitude of the application is going to increase?<br>
6)Design might change frequently as it should be adaptable to trial and error approach.
7)We need to focus on 2 requirements<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)Direct needs - Main feature of that application<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)Indirect needs - Providing a better Performance of the application<br>

