## 5.1 Flow of Control types
1. Sequential
2. Method (Function) calls
3. Selection 
4. Looping
## 5.2 Equality and Comparison Operations
<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>


</head>

<body>
<!--StartFragment-->



Relationa   Operators | Meaning
-- | --
== | is   equal to
!= | is   not equal to
< | is   less than
<= | is   less than or equal to
\> | is   greater than
\>= | is   greater than or equal to


<!--EndFragment-->
</body>

</html>


## 5.3 Logical Operators

<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>


</head>

<body>
<!--StartFragment-->



Logical   Operator | Type   (number of operands) | Meaning
-- | -- | --
! | Unary | NOT
&& | Binary | AND
\|\| | Binary | OR



<!--EndFragment-->
</body>

</html>

## 5.4 Truth Table

<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>


</head>

<body>
<!--StartFragment-->



a | b | !a | a && b | a \|\| b
-- | -- | -- | -- | --
true | true | false | true | true
true | false | false | false | true
false | true | true | false | true
false | false | true | false | false



<!--EndFragment-->
</body>

</html>

## 5.5 _if_ Statement

* Used when the program should perform an operation for one set of data, but do nothing for all other data.
* if is used to check a specific condition whether it is True or False
* it allow the programme to execute the following code if the code is true and ignore it if the condition is false
* used when the execution of some code depends on some conditions

![image](https://github.com/mazawi/Teaching-Java/assets/45329653/7850aa28-ac08-4bf1-82ad-7989f1786294)

Example: check if a number is positive
```cpp
public class Main 
{
  public static void main(String[] args) 
  {
    int x = 5;
    if (x >  0)
    {
       System.out.println("Positive");
    }
  }
}
```
[Open the example here](https://github.com/mazawi/Teaching-Java/blob/main/CH_05_Flow_Control/CH_05_Flow_Control/IF_Ex1.java)
## 5.6 _if / else if /_ else Statements

![image](https://github.com/mazawi/Teaching-Java/assets/45329653/ba4b2ded-8db9-47c1-8225-ef40dc1f8d11)

![image](https://github.com/mazawi/Teaching-Java/assets/45329653/aca74219-aba3-4f6f-ad18-18001c2736c1)


```cpp
public class Main 
{
  public static void main(String[] args) 
  {
    int x = 5;
    if (x >  0)
    {
       System.out.println("Positive");
    }
    else if (x < 0)
    {
       System.out.println("Negative");
    }
    else
    {
       System.out.println("Zero");
    }       
  }
}
```

Example
```cpp
//write a programme that prints the value of the numbers (1, 2, 3) in words

public class Main
{
	public static void main(String[] args) 
	{
	    int x = 4;
	    if (x ==1)
	    {
	        System.out.println("ONE");
	    }
	    else if (x == 2)
	    {
	        System.out.println("Two");
	    }
	    else if (x==3)
	    {
	        System.out.println("Three");
	    }
	    else
	    {
	        System.out.println("The number is out of range");
	    }
		
	}
}
```