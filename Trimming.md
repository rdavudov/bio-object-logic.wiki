## Trimming
Trimming means to remove tags from Bio Object instance. There several methods of trimming.

## trim()
This methods removes all keys which are not found in the dictionary. For example:
```java
Car c = new Car() ;
c.set(Car.PRODUCER, "Ford") ;
c.set(Car.YEAR_OF_PRODUCTION, 2019) ;
c.set(Car.FUEL_EFFICIENCY, 17.8) ;
c.set("undefined_tag", "Hello world") ;

c.trim() ;
```
**undefine_tag** will be removed after trimming. ```trim()``` checks only Bio Object tags it doesn't check inner Bio Objects.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<car type="Car" code="28201">
    <fuel-efficiency type="Double">17.8</fuel-efficiency>
    <producer type="String">Ford</producer>
    <year-of-production type="Integer">2019</year-of-production>
</car>
```

## trimAll()
```trimAll()``` doesn't same this as ```trim()``` but also goes deeper to trim inner Bio Objects recursively.

```java
Engine e = new Engine() ;
e.set(Engine.CAPACITY, 4000);
e.set("undefined_tag", "Hello Engine") ;

Car c = new Car() ;
c.set(Car.ENGINE, e) ;
c.set(Car.PRODUCER, "Ford") ;
c.set(Car.FUEL_EFFICIENCY, 17.8) ;
c.set("undefined_tag", "Hello World") ;
```
```java
c.trim() ;
System.out.println(c.toXml());
```
Here **undefined_tag** inside ```c``` will be removed but **undefined_tag** inside ```e``` will remain.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<car type="Car" code="28201">
    <engine type="Engine" code="20998">
        <capacity type="Integer">4000</capacity>
        <engine-type type="EngineType">vee</engine-type>
        <horse-power type="Integer">250</horse-power>
        <number-of-cylinders type="Integer">6</number-of-cylinders>
        <undefined-tag type="String">Hello Engine</undefined-tag>
    </engine>
    <fuel-efficiency type="Double">17.8</fuel-efficiency>
    <producer type="String">Ford</producer>
    <year-of-production type="Integer">2019</year-of-production>
</car>
```
```java
c.trimAll() ;
System.out.println(c.toXml());
```
We result in following XML:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<car type="Car" code="28201">
    <engine type="Engine" code="20998">
        <capacity type="Integer">4000</capacity>
        <engine-type type="EngineType">vee</engine-type>
        <horse-power type="Integer">250</horse-power>
        <number-of-cylinders type="Integer">6</number-of-cylinders>
    </engine>
    <fuel-efficiency type="Double">17.8</fuel-efficiency>
    <is-new-car type="Boolean">false</is-new-car>
    <producer type="String">Ford</producer>
    <year-of-production type="Integer">2019</year-of-production>
</car>
```
Now both undefined tags are removed.