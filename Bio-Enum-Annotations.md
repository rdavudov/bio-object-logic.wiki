## Bio Enums
You can also define enums inside dictionary. These enums can be used as tags and will be serialized as integers. Also enum values can be exported/parsed from XML/JSON.

Bio Enums are classes and must extends ```com.linkedlogics.bio.BioEnum```. Since Bio Enums are treated as numbers in [Bio Expressions](Bio-Expressions), this inheritance is required. 

**Note that** ```class BioEnum ``` **extends** ```Number```. 

## @BioEnumObj
This annotation is used to define which class holds enum definitions. As following:
```java
@BioEnumObj
public class EngineType extends BioEnum {
    public EngineType(int ordinal, String name) {
        super(ordinal, name);
    }
	
    public final static EngineType VEE = new EngineType(0, "vee");
    public final static EngineType INLINE = new EngineType(1, "inline");
    public final static EngineType ROTARY = new EngineType(2, "rotary");
}
```
Also it contains several optional properties. 
- ```code()``` codes are auto-generated if not provided. **code** is used in serialization to indicate which Bio Enum is serialized. 
- ```type()``` types are auto-generated as class name. **type** is used to define [composition](Composition) enum tag type. 
- ```dictionary()``` is used to define dictionary id.

Dictionary will automatically search for ```public final static``` class fields of enum type and add them to the dictionary.
