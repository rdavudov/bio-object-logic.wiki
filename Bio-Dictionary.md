## Bio Dictionary
Bio Dictionary is a single entity to manage all Bio Object definitions from same place. There can be multiple dictionaries configured by ```dictionary``` property inside annotations. Dictionary holds information about Bio Objects as BioObj, Bio Enums as BioEnumObj and Super Tags and Functions. 

Bio Dictionary is built by ```BioDictionaryBuilder``` as following:
```java
new BioDictionaryBuilder().build(); 
```
But ```BioDictionaryBuilder``` has other several methods.
- ```addPackage()``` to specify package mask to traverse for Bio Object annotations
- ```addProfile()``` to add [profiles](Bio-Objects-Annotations#bio_profiles)