# Principles of OOP:

                    1. Inheritance
                    2. Encapsulation
                    3. Polymorphism
                    4. Abstraction

## Detail:

### Inheritance:  

        It is defined as a process where one class acquires properties of another. The subclass inherits
        members of the superclass and hence promotes code reuse. The subclass itself can add its own new 
        behavior and properties. The **Java.lang** Object class is always at the top of any class Inheritance
        hierarchy.

### Syntax:

           Class Super {
             
              ---------
              ---------
              ---------

            }

          Class Sub Extends Super {

              ---------
              ---------
              ---------

           }

### Encapsulation:

            It is a mechanism of wrapping the data (variables) and code acting on the data (methods)
            together as single unit. In encapsulation the variables of the class will be hidden from other
            classes, and can be accessed only through the methods of their current class, therefore it is
            known as data hiding.

### For achieving encapsulation in java:

            1. Declare the variables of class as private.
            2. Provide public setter and getter methods to modify and view the variable values.

### Example:

            Class Employee {
            
              Private Int Employeeid;

            Public Int getEmployeeid() {

            return employeeid;

           }
 
           Public getEmployeeid(Int employeeid) {

           this.employeeid = employeeid;

           }

### Polymorphism:

           Polymorphism is the ability of an object to take on many forms. The most common use of polymorphism
           in OOP occurs when a parent class reference is used to refer to a child class object.

### Example:

           public Interface Vegetarian {}
           public class Animal {}
           public class Cat Extends Animal implements Vegetarian {}

### Abstraction:

          It is a process of hiding the implementation details from the user, only the functionality will
          be provided to the users. It means user will have the information on what the object does instead 
          of how it does it. 

            

          
 
             
