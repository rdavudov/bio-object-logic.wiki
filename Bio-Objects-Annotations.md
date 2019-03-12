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

