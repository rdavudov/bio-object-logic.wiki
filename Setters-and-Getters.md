## Setters and Getters
Bio Object provides default set and casted get methods already. For example:
```java
Car c = new Car() ;
C.set(Car.PRODUCER, "Ford") ;
C.set(Car.YEAR_OF_PRODUCTION, 2019) ;
C.set(Car.FUEL_EFFICIENCY, 17.8) ;
C.set("undefined tag", "Hello world") ;

c.getString(Vehicle.PRODUCER) ;
c.getInt(Vehicle.YEAR_OF_PRODUCTION) ;
c.getDouble(Vehicle.FUEL_EFFICIENCY) ;
c.get("undefined tag") ;
```
or you can still write standard setter/getters as following:
```java
@BioObj
public class Car extends BioObject {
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
  
  public void setProducer(String producer) {
    set(PRODUCER, producer) ;
  }

  public String getProducer() {
    return getString(Vehicle.PRODUCER) ;
  }

  public void setYearOfProduction(int yearOfProduction) {
    set(YEAR_OF_PRODUCTION, yearOfProduction) ;
  }
  
  public in getYearOfProduction() {
    return getInt(Vehicle.YEAR_OF_PRODUCTION) ;
  }
}
```
## Removals
There are also several methods for removing tags from Bio Object. 
```java
c.remove(Car.PRODUCER) ;
c.remove(Car.YEAR_OF_PRODUCTION) ;
c.remove("undefined tag", "Hello world") ;
```
Or to remove all tags you can call ```clear()``` or ```empty()```
```java
c.clear() ;
c.empty().set(Car.PRODUCER, "Ford") ;
```
The only difference is ```empty()``` returns current Bio Object instance or this.