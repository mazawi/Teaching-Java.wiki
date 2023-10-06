# 2 Programming Building Blocks
## 2.1 Java Application Structure
* All programs consist of at least one class.
#### Example
```c
package labexe2;
public class Labexe2 {

    public static void main(String[] args) {
        int num1 =125;
        int num2=28;
        int num3=-25;
        int avg=(num1+num2+num3)/3;
        
        System.out.println("Num1 = "+ num1);
        System.out.println("Num2 = "+ num2);
        System.out.println("Num3 = "+ num3);
        System.out.println("Average = "+ avg); 
    } 
}
```
* Java source code file must have same name as class with  _\.java_  extension\.

## 2.2 Identifiers - Symbolic Names

* <span style="color:#000000">Identifiers are used to name classes\,  variables\, and methods</span>
* Identifier Rules:
  * Must start with a Character 
    * A \- Z\, a \- z\, \_\, $\, and Unicode letters
  * Can contain essentially any number of letters and digits\, but no spaces
  * Case sensitive
    * _Number1_  and  _number1_  are different
  * Cannot be keywords or reserved words
#### Examples

* Are these identifiers valid?
```c
taxRate
```
  * Yes\.
```c
char
```
  * No\.  _char_  is a keyword
```c
intNumber
```
  * Yes\, The keyword  _int_  is embedded\, but the identifier is not identical to a keyword\.
```c
2008Taxrate
```
  * No\. The identifier starts with a digit
### A Simple Java Program
```c
public class Hello
{   
public static void main(String\[] args)
  {   
   System.out.println("Hello World!");
  }
}
```
## 2.3 Structure of Java programs
```c
public class **<name>** 
{
    public static void main(String[] args) 
   {
        <statement(s)>;
    }
}
```
Every executable Java program consists of a class...
that contains a method named main...
that contains the statements to be executed
The previous program is a class named Hello, whose main method executes one statement named System.out.println

