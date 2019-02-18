## Single Responsibility Principle
### Every class in a project should only have a single responsibility. 

A responsibility can be thought of a reason to change, so the class should have only one reason to change

By following SRP, OOP design will become much more flexible and modular.

But it is difficult to segregate the Single Responsibility.

[Understanding the Class Design and Single Responsibility](https://www.quora.com/What-is-single-responsibility-principle-and-why-it-is-important-in-software-development)

## Open Close Principle

_Modification is NOT BUG FIXING, Rather addition of Features/ Change in Responsibility._

Adding New Features.
A class should be open to Extension
Close to Modification

In the given example the switch case with enumeration is changed to Inheritance.

Reason:
Robust Test ability
Not to disturb the Existing functionality while adding new functionality/features.

Advantage:
Polymorphism

Can be Achieved by:
By Inheritance.
e.g Marking the Method as Virtual

Liskov Substitution Principle:
The parent object should be able to replace the child object with polymorphism.

## Interface Segregation Principle
* use