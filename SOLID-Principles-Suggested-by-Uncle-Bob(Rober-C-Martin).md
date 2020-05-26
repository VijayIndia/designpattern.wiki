1.Single Responsibility Principle<br>
2.Open-Closed Principle<br>

## Single Responsibility Principle:
1. Each class should have only 1 responsibility.<br>
2.DAO class should have only Data Access responsibility, Model class should have only getters & setters and so on.<br>

## Open-Closed Principle:
1. Class should be open for Extension but it should be closed for Modification<br>
2. Only the Callers can be changed whereas the implemented classes shouldn't be changed.

## Liskov Substitution Principle:
1. Substitute a subclass in place of Base class without breaking any properties.

## Interface Segregation principle:
1.Its the process of splitting a bigger Interface into multiple smaller interfaces.<br>
2. Reason is "The implementation class doesn't need to implement all the unnecessary methods of that big interface".**YAGNI** (**Y**ou **A**in't **G**onna **N**eed **I**t)<br> 
3. Instead of implementing the big interface we can now implement the smaller interface.<br>

## Dependency Inversion Priciple:
It has 2 rules<br>
i)High-Level module should not depend on Low-Level module.Both High & Low level modules should depend on Abstractions.<br>
ii)Abstractions shouldn't depend on details, details should only depend on Abstraction.