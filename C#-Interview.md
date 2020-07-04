C# is an **object-oriented programming** language that runs on the **.NET Framework**.

# What is OOP?
* Encapsulation
* Inheritance
* Polymorphism
* Abstraction (Abstract class / Interface)


## Some definitions and notes
* Overloading - the same method name but different parameters and return value (within 1 class). E.g. overloaded constructors
* in C# there is also "internal" access modifier (The code is only accessible within its own assembly, but not from another assembly.)
* "protected internal" and "private protected" modifiers
* Overriding Methods. Polymorphism uses inherited methods to perform different tasks. (same name different body)
* The base class method by default overwrites the child method. So don't forget to use **virtual** (in base) + **override** (in child)
* Abstract class - cannot by instanciated. **May** contain abstract methods. But also can contain implemented methods (with body). **abstract class Animal{}**
* Abstract method - method w/o a body
* If in base class there is an **abstract** method in child class only **override** is required (abstract already means virtual in the base, so virtual in base is not used for abstract methods)
* An interface is a completely "abstract class", which can only contain abstract methods and properties (with empty bodies):  **interface Animal{}** 
* By default, members of an interface are abstract and public. Note: Interfaces can contain properties and methods, but not fields.
* You do not have to use the **override** keyword when implementing an interface (it is already obvious)
* An interface cannot contain a constructor (as it cannot be used to create objects)

# What is .NET Framework?

# Related definitions
* An **IDE** (Integrated Development Environment) is used to edit and compile code

# Features
* indexing starts with 0
* strings work like arrays: string s -> s[0]
* everything is an object with properties
* exists else if () statement: short form is done with ?:
* exists switch-case-break
* **LOOPS:** while,do-while,for, foreach with break and continue
* create an array: type[] name = new type [length] OR = {value1,values2...}
* Incheritance is done so **Class Car:Vechicle**
* try{}catch{}finally{}
* Cast type explicit with **(int) myDoubleVar** = Convert.ToInt32
* % - modulus operator (5%2 = 1)
* != not equal
* & - logical (mostly should not be used)  AND  && - does not calculate RHS if LFS is false
* | - logical OR    ||   
* ^ - logical XOR   the same as !=
* In C# there are properties: A property is like a combination of a variable and a method, and it has two methods: a get and a set method
* sealed keyword does not allow to create a child class: **sealed class Vehicle** 
*  C# does not support "multiple inheritance" (a class can only inherit from one base class). However, it can be achieved with interfaces, because the class can implement multiple interfaces. Note: To implement multiple interfaces, separate them with a comma (see example below).

# Types
* bool
* An enum is a special "class" that represents a group of constants **enum Levels {}**


* string
* int
* long (L)
* char
* float (F)
* double (D)
* const int/string...
* int[]...
*

# Important Properties and Methods
* .Length
* .ToUpper()
*


# Useful functions
* Convert.ToString(var) / .ToInt32/
* Concole.WriteLine() / Concole.ReadLine()
* Math.Max/Min/Sqrt/Round
* $ operator
```C#
string firstName = "John";
string lastName = "Doe";
string name = $"My full name is: {firstName}{lastName}";
```
* switch-case construction:
```C#
int day = 3;
switch (var)
{  
case 1: 
    Console.WriteLine("Today is Saturday");
    break;
case 2:
    Console.WriteLine("Today is Sunday");
    break;  
default:
    Console.WriteLine("Looking forward to the Weekend");
    break;
}
```
* Array.Sort(array)
* String.Substring()
* String.IndexOf
* using System.IO;  File.WriteAllText();  // use the file class with methods
