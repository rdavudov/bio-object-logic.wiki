## XML Processing
Bio Objects can be exported to XML by just calling ```toXml()``` method.
```java
@BioObj
public class Car extends BioObject {
	@BioTag(type="String", isInheritable=false)
	public static final String PRODUCER = "producer" ;
	@BioTag(type="Engine")
	public static final String ENGINE = "engine" ;
	@BioTag(type="Integer", initial="2007")
	public static final String YEAR_OF_PRODUCTION = "year_of_production" ;
	@BioTag(type="Boolean", expression="year_of_production > 2016")
	public static final String IS_NEW_CAR = "is_new_car" ;
	@BioTag(type="String", isExportable=false)
	public static final String KEY_PASSWORD = "key_password" ;
	@BioTag(type="Long", isEncodable=false)
	public static final String MILEAGE = "mileage" ;
}

@BioObj
public class Engine extends BioObject  {
	@BioTag(type="Integer", initial="3200")
	public static final String CAPACITY = "capacity" ;
	@BioTag(type="Integer", initial="250")
	public static final String HORSE_POWER = "horse_power" ;
	@BioTag(type="Integer", initial="6")
	public static final String NUMBER_OF_CYLINDERS = "number_of_cylinders" ;
	@BioTag(type="EngineType", initial="vee")
	public static final String ENGINE_TYPE = "engine_type" ;
}
```
```java
Engine e = new Engine() ;
e.set()
Car c = new Car() ;
c.set(Car.ENGINE, e) ;
c.set(Car.PRODUCER, "Toyota") ;
c.set(Car.KEY_PASSWORD, "12345") ;
