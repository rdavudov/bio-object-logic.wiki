## String Interpolation
String interpolation is also supported by ```${  }$``` tokens. Also parsing is a little bit different. 
```java
BioExpression expr = BioExpression.parseFormatted("My name is ${student.name}$. I am ${student.age}$ years old.") ;
```
When we call it using a student Bio Object we get following result.
```java
Student s = new Student() ;
s.set(Student.NAME, "Daniel") ;
s.set(Student.AGE, 18) ;

String interpolated = (String) expr.getValue(s) ;
System.out.println(interpolated) ;
```
```
My name is Daniel. I am 18 years old.
```