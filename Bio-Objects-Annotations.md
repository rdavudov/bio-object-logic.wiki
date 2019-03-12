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
- ```type()``` indicates types can be used in Bio Objects. This information is used in lots of places such as seriazliation, XML parsing, JSON parsing, formatting etc. Here are supported [types](#bio_types) 
- ```isArray()``` indicates this field contains array of ```type()```
- ```isList()``` indicates this field contains list of ```type()```
- ```isEncodable()``` by default all tags are encodable or serializable. If want a tag not to be serialized then this property must be ```false```
- ```isExportable()``` by default all tags are exportable to XLM/JSON. If want a tag (for example password) not to be exported then this property must be ```false```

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




