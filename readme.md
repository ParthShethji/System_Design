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




##  Design Patterns
###  SOLID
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

### DRY - Dont repeat urself
Create resusable components,  if 2 classes use the same fucntion create a parent calss with the same function and extend the other classes to it
Dont hardcode values


### KISS - keep it simple & stupid
Thsts it

### YAGNI - you arent gonna need it
Implement only features that are needed. Adding unnecessaty features takes time and increases complexity also


## Creational Design Patterns - V IMP
Basically used for object creation  to make it centralised and streamlined maing it easy and flexible for mainrainence

### Signleton Design pattern - IMP
Like a factory maanger, one person incharge of creating the most imp product. THe singleton pattern ensures only one instance of class thorught code
eg - single db conn, logging, threadpooling, config setting

1. Problem - multiple isntance of logger wasting the resources
2. we do this by modifiying constructor such that only once the creation of instance takes place  and it probides global point of access to that instance.
3. If there are multiple threads and lets say thread a came and jsut before assigning in race conedition thread b also came and created its thread this will create another thread. So we can use synchronized block to make it thread safe.Making only 1 thread can access the block at a time.
4. But theres one more problem here- even though we have managed as each thread needs to go through synchronised block it makes our system slow and adds overthread, so we will add double check logging, meaning we synchronise only when the logger or the objecxt is null. so when its not null multiple threads can use this This is btw called <b>Double check Logging</b>
4. Easy to manage and consistent accross systems

### Factory Design pattern - V IMP
Produce diff types of product handled by factory. Instead of creating single ghe create family of object. 

1. Donot take riskt to initialise the object maually becuase modifing it later becomes messy and what if object xreation logic itself is changed or if completely new object is to be added
2. Here we create object in centralised manager all the objects will be stored in this factory itself
3. ITs scalable and to add new type of vehcile type or modify existing ones. Also its encapsulated as the clent(main.java) doesnt need to know
4. In interviews if you dont get anything just say i am using this

### Abstract Factory Pattern
Create multible and diff types of product
eg - creating UI IMportant makes. platform specific 

1. Lets say if we have multiple objects that need to be insitalised and even if we need 2 lines then the code we ill be very big and it also fail our open close principle.
2. Instead of modifying create vehicle method each time we create separate factories. in vehicle factories there weill be honda factory, mercedez factory, etc and main vehicle will be abstract factory. so as name suggests it abstracts(hides) complex details
3. This makes our code in readability, maintainability and iin decoupling and easier to maintain

### Builder Pattern --V, IMP
THink of it as custom order. IT lets you break down pattern into steps

1. Idea when object ahs many attribultes or optional attributes as if there are huge combinations that would not be good code and even adding one attribute will exponentially increase number of contructors
2. Builder (carBuilder) as setter class we define all the setters in this and also getters that are defined in org class (car)
3. Example - Building complex meals (mixing diff food, toppings, extra sauce) or for user profile creation with preference
### Prototype Pattern
Simple make copy of product. saves time and resources
eg - cloning objects