**# Mutable and Immutable Objects**

Mutable objects have fields that can be changed, immutable objects have no fields that can be changed after the object is created. 

A very simple immutable object is a object without any field. (For example a simple comparator implementation).

`class Mutable{`

  `private int value;`

  `public Mutable(int value) {`

     `this.value = value;`

  `}`

  `getter and setter for value`

`}`

`class Immutable {`

  `private final int value;`

  `public Immutable(int value) {`

     `this.value = value;`

  `}`

  `only getter`

`}`

**String**

String which are widely used  in Java programming , are a sequence of characters. In the Java programming language, strings are objects. 

The Java platform provides the string class to create and manipulate strings.

**Creating Strings:**

The most direct way to create a string is to write: 

String greeting = "Hello world!" ;

Whenever it encounters a string literal in your code, the compiler creates a string object with its value in this case , "Hello world!".

As with any other object , you can create string object by using the new keyword and a constructor. The string class has eleven constructor that allow you to provide the initial value of the string using diffrent sources, such as an array of characters.

public class StringDemo{

   public static void main(String args[])
{

      char[] helloArray = { 'h', 'e', 'l', 'l', 'o', '.'};

      String helloString = new String(helloArray);  

      System.out.println( helloString );

   }

}
