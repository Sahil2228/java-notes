- Object is a block of memory that has collection of properties and methods.
- for creating object we need blueprint and constructor.
- when programmer failed to create contructor then it creates a no argument by default constructor.
- new operator creates a block of memory and returns the address. 
- address is stored in object type of reference variable.



#nonstaic variables
- we need to create objects to load the non static members of the class and these are the members of the objects and are being initialized in the heap area.

#constructor
- constructor is a special member of the class. 
- there are 2 types of constructor.
- no argument and parameterized.
- when we need to initialized object members during object loading process then for that we need parameterized constructor.
- created only once.
- constructor name and the class name should be same.
- we have no argument and parameterized constructor both in a class of the same name this is known has constructor overloading.
- it is a good practice to create no argument constructor has well because in the future we will use orm model.

#this 
- while loading data if object variable name and local variable name is same then we need to write this which returns the address of the object.
- this stores the address of the object and it is present inside the object class.

#nonstatic methods
- create non static methods in the objects only has a behaviour because there it can access the objects members.

#initializer
- non static initializer block works before the constructor.
- while object creation if we need to do any task then we create these.
- we can write it in constructor or in other block we write in other block usually.
- we have single line initializer and multiline initializer.
- they execute while object loading process it is the 3rd hidden statement.

#static members.
- it is used for task which does not need objects and these are called has utility methods.