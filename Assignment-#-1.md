
** # What is Object in Java?**

An object can be a variable a data structure or a function. In the class based object oriented programming paradigm, “object” refers to a particular instance of a class where the object can be a combinations of variables  , functions and data structures. As the object oriented implies objects are keys to understanding object oriented technology. You can look around you now and see many examples of real world objects your dog , your desk , your  television set and your book.

**## Defination :-** 

“An object is a software bundle of variables and related methods.”

**# What is Class in Java ?**

A class is nothing but a blueprint or a template for creating different objects which defines its properties and behaviors. Java class objects exibit the properties and behavior define by its class. A class can contains fields and methods to describe the behavior of an object. 

**## What does java class consist :-** 

	When we create class in java the first step is keyword “class” and the name of the class or the identifier we can say.  
	Next is class body which starts with curly braces {} and between this all things related with that class means their property and method will come here. 

**## Template is :**

Class(name of the class){
(Here define number of class)
}

**# Diffrence between Object and Class in Java :-**

Sr.No	Object	Class
1	Object is an instance of a class.	Class is a blueprint or a template from which objects are created.
2	Object is a real world entity such as pen, laptop, mobile, bed, keyboard etc..	Class is a group of similar objects .
3	Object is a physical entity.	Class is a logical entity.
4	Object is created through new keyword   mainly e.g. Student S1=new student();      .                                         	Class is declared using “class “ keyword.
5	Object created many times as per requirement.	Class is declared once.
6	Object allocates memory when it is created.	Class does not allocates memory when it is created.

**# What are Primitive Data types in Java? **

Java  has eight primitive data types : Byte , short , int , long , char , Boolean , float ,  and double. Anything else is a non-primitive type. A primitive is a basic data type that’s not built out of other data types. It can only represent one single value.

**# What are Non-Primitive Data types in Java? **

A variable of a non-primitive type doesn’t contain the value directly, instead it is a refrence ( similar to a pointer) to an object. ( It  is not possible in Java to create  user defined value types).

# **Diffrence between Primitive and Non-primitive Data types :-**

The main value is in their actual “value”. Primitive data types are all defined by the language specifications are standard across all platform and their value is merely a number. 

	Boolean (1 bit)
	Byte ( 8 bits)
	Short (16 bits signed integer)
	Char (16 bit signed integer)
	Int (32 bit signed integer)
	Long (64 bit signed integer)
	Float (32 bit signed floating point)
	Double (64 bit signed floating point)

Note that byte, short, char , and int are all actually stored in 32 bits with the excess bits being ignored for the “shorter” value type.
Primitive types always have a value i.e. number. The default initialization value for the instance and class (static) variable with 0 (for Boolean it is the literal “false”).

Non-primitive are “Refrence-types”. These include class-based types, either core library defined or user defined, or array types ( no class definition). The value assigned to variables of reference type will either be a reference to an object or null. A null value meaning it does not currently refers to any instance in memory is initialization default for instance and class variables.

