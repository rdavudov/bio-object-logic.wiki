## Quick Start

Bio Objects can be defined using @annotations or inside XML configuration. Here is an example:
```java
@BioObj
public class Vehicle extends BioObject {
  @BioTag(type="Integer")
  public static final String YEAR_OF_PRODUCTION = "year_of_production" ;
  @BioTag(type="String")
  public static final String PRODUCER = "producer" ;
  @BioTag(type="Integer")
  public static final String ENGINE = "engine" ;
  @BioTag(type="Integer")
  public static final String CYLINDERS = "cylinders" ;
  @BioTag(type="Double")
  public static final String FUEL_EFFICIENCY = "fuel_efficiency" ;
}
```
Here we annotate a class ```Vehicle```  which extends ```BioObject``` by annotation ```@BioObj``` and also we annotate its fields which will be used in serialization, xml/json mapping, formatting etc. by annotation ```@BioTag```.


First of all we need to create dictionary which is done by following code. Bio Dictionary finds all annotated classes and fields and give them an id(or code). This code is being used during serialization instead of serializing String names. 
```java
 new BioDictionaryBuilder().build(); 
 ```
 also you can specify package root for Bio Objects traversal.
 ```java
 new BioDictionaryBuilder().addPackage("com.linkedlogics.bio.test").build();
 ```
 
 After dictionary is created you can instantiate your objects either by default constructor
 ```java
 Vehicle v = new Vehicle() ;
 ```
 or by dictionary factory methods
 ```java
 Vehicle v = BioDictionary.getDictionary().getFactory().newBioObject(Vehicle.class) ;
 ```
Difference is in that second method will use latest concrete class in the classpath which extends Vehicle and adds some more tags. If you use first method you will get an instance of exact ```Vehicle``` class. 

You can also provide initial values as Bio Object to factory method where new Bio Object will contain all those initial values as following:
 ```java
BioObject initials = new BioObject() ;
initials.set("producer", "Toyota") ;

Vehicle v = BioDictionary.getDictionary().getFactory().newBioObject(Vehicle.class, initials) ;
 ```
