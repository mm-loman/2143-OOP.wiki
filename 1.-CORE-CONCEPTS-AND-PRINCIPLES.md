# _CORE CONCEPTS_

## Class

A class is a template for storing data as well as methods to manipulate them within one structure.

> class Animal {    
> public:  
> &nbsp;&nbsp;&nbsp;&nbsp; // attribute  
> &nbsp;&nbsp;&nbsp;&nbsp; string type;  
>  
> &nbsp;&nbsp;&nbsp;&nbsp; // constructor  
> &nbsp;&nbsp;Animal(string t) {  
> &nbsp;&nbsp; type = t;  
> &nbsp;&nbsp;}  
>  
> &nbsp;&nbsp;&nbsp;&nbsp; // method  
> &nbsp;&nbsp;&nbsp;&nbsp;void hello() {  
> &nbsp;&nbsp;&nbsp;&nbsp; cout << type << " says hello!" << endl;  
> &nbsp;&nbsp;}  
> }



## Object

An object is a specific instance of a class which holds data created by a default constructor or manual manipulation.

> Animal A1("Tiger");  
> Animal A2("Alligator");  
>  
> // method call  
> &nbsp;&nbsp; A1.hello(); &nbsp;&nbsp; // output: Tiger says hello!  
> &nbsp;&nbsp; A2.hello(); &nbsp;&nbsp; // output: Alligator says hello!  

## Constructor
A method defined within a class that is called when an object is created, setting initial values for the object.  

> &nbsp;&nbsp;&nbsp;&nbsp; // constructor  
> &nbsp;&nbsp;Animal(string t) {  
> &nbsp;&nbsp; type = t;  
> &nbsp;&nbsp;}  

## Method
A function defined within a class that utilizes or manipulates data within objects from the class  

>  &nbsp;&nbsp;&nbsp;&nbsp; // method  
> &nbsp;&nbsp;&nbsp;&nbsp;void hello() {  
> &nbsp;&nbsp;&nbsp;&nbsp; cout << type << " says hello!" << endl;  
> &nbsp;&nbsp;}

## Instance Variable

A variable unique to a specific object created from a class. Each instance variable is unique to its object.

> // Instance variables  
> &nbsp;&nbsp;A1.type = Buffalo  
> &nbsp;&nbsp;A2.type = Snake

# _CORE PRINCIPLES_

## Polymorphism  

## Inheritance  

## Encapsulation  