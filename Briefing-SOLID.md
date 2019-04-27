## Single Responsibility Principle
_Every class in a project should only have a single responsibility._ 
* i.e, only required functionality, No logging and unnecessary stuff apart from business.
* A responsibility can be thought of a reason to change, so the class should have only one reason to change

* By following SRP, OOP design will become much more flexible and modular.

* But it is [difficult](https://www.quora.com/What-is-single-responsibility-principle-and-why-it-is-important-in-software-development)
 to segregate the Single Responsibility.


## Open Close Principle

_[Modification](https://github.com/suniladhya/SolidPrinciples/blob/master/SolidPrinciples/SolidPrinciples/Customer.cs) is NOT BUG FIXING, Rather addition of Features/ Change in Responsibility._

#### While adding New Features, A class should be open to Extension but close to Modification

In the given example the switch case with enumeration is changed to Inheritance.

_Reason:_
* Robust Test ability.
* Not to disturb the Existing functionality while adding new functionality/features.

_Advantage:_
* Polymorphism

_Can be Achieved by:_
* Inheritance.
e.g Marking the Method as Virtual

* Code Snippet: 
    ```
    public virtual float CalculateDiscount()
        {
            Discount = 0;
            try
            {
                /*
                 *
                 * Incasse Switch case is used, thee main problem is , 
                 * when ever a new customer is added, A new case needs to be added.
                 * Again the test cases needs to be re-written 
                 * It leads to breaking the Open Close Principle.
                 * Hence Switch case need to be replaced by Inheritance
                 * 
                 */
                switch (type)
                {
                    case CustomerType.GoldCutomer:
                        Discount = 30;
                        break;
                    case CustomerType.SilverCustomer:
                        Discount = 20;
                        break;
                    case CustomerType.EnquiryCustomer:
                        Discount = 5;
                        break;
                    default:
                        Discount = 0;
                        break;
                }
            }
	}



## Liskov [Substitution](https://stackify.com/solid-design-liskov-substitution-principle/) Principle:

* The parent object should be able to replace the child object with polymorphism.

_Can be Achieved by:_
* Assigning child Instance to Parent class reference.

_Advantage:_
* Whenever working in a Team there is a dependency among the Team members.
When there is any critical dependency on a certain functionality is there, The progress may be hampered. Resulting in
delay in delivery. Hence in such Situation Interfaces can be used. The Methods and the property will be used via interfaces. And a continuation in work can be achieved.

_**Note:** A reference of a Interface/ Abstract class can hold the instance of underlying concrete class._
## Interface Segregation Principle

* No client should be forced to depend on methods it does not use
* When a new functionality needs to be provided without forcing the existing "Instances" to use the new Implementation.

_Can be Achieved by:_
* Create a new Interface and Inherit the existing base.
* Use the new interface for having new functionality (_Using Methods_).
* Create instance of new interface (_Implementation of new functionality_),
** Use the instance to create new objects to take advantage of new implementation.

**Note:** _It is good not to change / disturb the existing instances that are already in use_

* Code Snippet:
    ```
    interface IRead:ICustomer
    {
        void read();
    }
    ...
    public class Customer : ICustomer, IRead
    { 
     //Code goes Here
    }
    ....
    IRead obj = new Customer();
    obj.Read();


## Dependency Inversion Principle
* High Level module should depend on Abstraction
  * Not on Low Level Module
* _Here the caller Injects the Dependent class as per requirement_
  * ```
    ICustomer c =new GoldCustomer(new EventViewer());
    public class GoldCustomer : Customer
    {
     public GoldCustomer(IErrorHandler errorHandler) : base(errorHandler)
      {
        
      } 
    }
* Only refer to Abstraction. not to concrete class.

* Other forms are 
  * IOC
  * Dependency Injection