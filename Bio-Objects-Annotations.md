Bio Objects Dictionary is being built commonly through annotations. Lets check all annotations one by one.
## @BioObj
```@BioObj``` is used to indicate that current class is a Bio Object and dictionary should store definitions about it. Any class which ```extends BioObject``` can be annotated with this annotation.
```java
@BioObj
public class Car extends BioObject {
...
}
```
Also it contains several optional properties. 
- ```code()``` codes are auto-generated if not provided. **code** is used in serialization to indicate which Bio Object's data is serialized. 
- ```name()``` names are auto-generated as snake case based on class name. **name** is used as a reference to Bio Object inside [Bio Expressions](Bio-Expressions).
- ```type()``` types are auto-generated as class name. **type** is used to define [composition](Composition) between Bio Objects. 
- ```dictionary()``` is used to define dictionary id. Bio Objects can have multiple dictionaries with their own objects. **code** must be unique within one dictionary. But if more projects are using Bio Objects it will be hard to maintain uniqueness of these codes. By having separate dictionary this problem can be managed.
- ```isLarge()``` by default all arrays/lists/objects lengths are encoded as **short** which may create problem when you try to serialize an byte array with length more than Short.MAX_VALUE (32767). Once this property is set all lengths are encoded as **int** which solves this problem but increases encoded bytes.

```java
@BioObj(code=1, dictionary=1, name="car", type="Car", isLarge=true)
public class Car extends BioObject { 
...
}
```

## @BioTag
Tags are fields inside Bio Objects which are serialized or parsed from XML or JSON. Using this annotation we define all necessary information to perform these operations.
- ```code()``` codes are auto-generated if not provided. **code** is used in serialization to indicate which tag's data is serialized.
- ```type()``` indicates types can be used in Bio Objects. This information is used in lots of places such as seriazliation, XML parsing, JSON parsing, formatting etc. Here are supported [types](#bio_types).
- ```isArray()``` indicates this field contains array of ```type()```.
- ```isList()``` indicates this field contains list of ```type()```.
- ```isEncodable()``` by default all tags are encodable or serializable. If want a tag not to be serialized then this property must be ```false```.
- ```isExportable()``` by default all tags are exportable to XLM/JSON. If want a tag (for example password) not to be exported then this property must be ```false```.
- ```isMandatory()``` by default is false and indicates that this tag must exist otherwise system will throw exception during validation.
- ```isInheritable()``` by default is true and indicates that this tag can be accessed and [inherited](Inheritance) in sub classes.
- ```initial()``` indicates initial value to be added while creating Bio Object instance.
- ```expression()``` indicates [Bio Expression](Bio-Expressions) to evaluate and put into the Bio Object.
- ```trimKeys()``` indicates keys to be trimmed while calling ```trim(String key)``` method.
- ```inverseTrimKeys()``` indicates keys to not be trimmed while calling ```inverseTrim(String key)``` method.

Here is an example with usage of above properties.
```java
@BioObj(code=1, name="car", type="Car")
public class Car extends BioObject {
	@BioTag(type="String")
	public static final String PRODUCER = "producer" ;
	@BioTag(type="String")
	public static final String MODEL = "model" ;
	@BioTag(type="Integer", initial="2019")
	public static final String YEAR_OF_PRODUCTION = "year_of_production" ;
	@BioTag(type="Boolean", expression="year_of_production > 2016")
	public static final String IS_NEW_CAR = "is_new_car" ;
	@BioTag(type="String", isExportable=false)
	public static final String KEY_PASSWORD = "key_password" ;
	@BioTag(type="Long", isEncodable=false)
	public static final String MILEAGE = "mileage" ;
	@BioTag(type="Integer", isArray=true, initial="1,2,3,4,5")
	public static final String GEARS = "gears" ;
}
```
## @BioSuperObj and @BioSuperTag
As discussed above each tag must belong to a Bio Object. Inside dictionary all tags a grouped under Bio Objs excluding super tags. Super tags are tags which doesn't belong to any Bio Object yet can be serialized inside it. Super tags are very useful in encoding system related information which we don't want to add to each Bio Object class such as "queue_time" or "processed_time" etc. 

In order to use it we need to define super tags inside any kind of class by ```@BioSuperObj``` annotations. For example:
```java
@BioSuperObj
public class MySuperTags {
	@BioSuperTag(type="Time")
	public static final String QUEUE_TIME = "queue_time" ;
	@BioSuperTag(type="Time")
	public static final String PROCESSED_TIME = "processed_time" ;
}
```
Now we can use above tags in any Bio Object.
```java
Order order = new Order() ;

order.set(MySuperTags.QUEUE_TIME, System.currentTimeMillis()) ;
order.set(MySuperTags.PROCESSED_TIME, System.currentTimeMillis() + 5) ;

Notification notification = new Notification() ;

notification.set(MySuperTags.QUEUE_TIME, System.currentTimeMillis()) ;
notification.set(MySuperTags.PROCESSED_TIME, System.currentTimeMillis() + 5) ;
```
Super tags are unique within dictionary. Again in order not to mess with them you can differentiate super tags by dictionary by adding ```dictionary``` property to ```@BioSuperObj``` annotation.
```java
@BioSuperObj(dictionary=1)
public class MySuperTags {
...
}
```
For better understanding it is practical to assign minus codes to super tags and add "_" before their tag name. Minus tag codes will make easy not to mix with actual Bio Object tags and tag names starting with "_" are considered as system hence they are not exported to XML or JSON.
```java
@BioSuperObj
public class MySuperTags {
	@BioSuperTag(code=-1, type="Time")
	public static final String QUEUE_TIME = "_queue_time" ;
	@BioSuperTag(code=-2, type="Time")
	public static final String PROCESSED_TIME = "_processed_time" ;
}
```

## <a name="bio_types"></a>Bio Types
- ```Byte```
- ```Short```
- ```Integer```
- ```Long```
- ```Float```
- ```Double```
- ```Boolean```
- ```String```
- ```UtfString```
- ```Time``` (is stored as Long but during XML/JSON processing exported as date String)
- ```BioObject``` (is composition of other Bio Objects)
- ```BioEnum```
- ```Properties``` (is composition of a Bio Object with no code/name/type just Keys and Values)




