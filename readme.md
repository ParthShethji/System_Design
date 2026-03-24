### LLD
It handles individual processes. 


HLD - will tell abt entire vision of system, its this that heps us maximise nimber of users.
LLD - code is accurately implemented

#### How To approach lld problem ?
    the evaluate ability to 
        1. class structures
        2. esign patterns
        3. relationships
        4. Impelementation details

1. first tell understand of the system
2. Then tell the user fourney (keep it short concise and ask if you want to add something)
3. Write down Entities they cna be booking, seats, payments, theatres
4. Identify core methods of each class
5. Then handle concurrency
6. Then talk about design patterns
7. Then implement some methods using this patterns
8. Imp. Do mention how you will handke exeptions



## OOPS



---

## SOLID
    Signle responsibility - Each class should serve one purpose

    Open close principle
    states that classes, modules, funcs should be open for extention but clopsed for modification. 

    Liskov subistiution principle
    says child class should be subsitutiong parent class seamlessly. ensues reliability while using polymorphismn. each child fully satisfies the functionality of its parent class 


    Interface segregation principle
    seggragation interfaces on basis of the principle or thier functionality
    Example - machine interface and u have all_in_one_printer and basic_printer. create multipe interfaces

    Dependecy inversion principle (DIP)
    Depend on abstraction i.e interfaces or abstract calsses rather than concrete classes
    Example - Notification service for Email and SMS or push notificaton

## DRY - Dont repeat urself
Create resusable components,  if 2 classes use the same fucntion create a parent calss with the same function and extend the other classes to it
Dont hardcode values


## KISS - keep it simple & stupid
Thsts it

## YAGNI - you arent gonna need it
Implement only features that are needed. Adding unnecessaty features takes time and increases complexity also