**Types of Design Pattern**<br>
&nbsp;&nbsp;&nbsp;&nbsp;1.Creational Design Pattern<br>
&nbsp;&nbsp;&nbsp;&nbsp;2.Behavioral Design Pattern<br>
&nbsp;&nbsp;&nbsp;&nbsp;3.Structural Design Pattern<br>


**Creational Design Pattern:**<br>

|Design Pattern|Usage||
|--------------|-----|---|
|Singleton Pattern|For a single class, if only one object needed to be created||
|Factory Pattern|For multiple class of same type(ex: Same parent class or Same interface), if an object needed to be created||
|Abstract Factory Pattern|For multiple factories of same type(ex: Same parent class or Same interface), if an object needed to be created||
|Builder Pattern|If an Complex object needed to be created(i.e different datatypes, optional fields) and it should be abstracted to the outside layer||
|Prototype Pattern|It copies the object(using clone) and provides a copy||

**Behavioral Pattern:**<br>

|Design Pattern|Usage||
|--------------|-----|--|
|Chain of Responsibility Pattern| Multiple operations are ordered one after the other|It links one object over the other, Ex it uses the same logic as LinkedList|
||||

** Applications of Design Pattern **<br>
Builder ( While Writing Unit Tests )<br>
Prototype ( Cloning )<br>
Adapter ( asList , toString )<br>
Chain Of Responsibility ( Logging )<br>
Singleton<br>
Factory ( Action Mapping )<br>
Proxy<br>
Observer ( Event Listener )<br>
MVC ( Web frameworks )<br>
Filter ( Criteria )<br>