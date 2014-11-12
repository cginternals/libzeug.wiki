The base class of all properties is `AbstractProperty`, which has two subclasses: `AbstractValueProperty`, whose subclasses store single values, and `AbstractPropertyCollection`, whose subclasses are property collections, which consist of multiple properties. 

The most important property collection is `PropertyGroup`, which stores arbitrary properties in a map using their names as the keys. The other type of property collection are array properties, which are instantiations of the `ArrayProperty` template. While they store an `std::array` of any type and length, they also manage a list of properties for each single value. Array properties inherit from both `AbstractValueProperty` and `AbstractPropertyCollection`.
 
In order to access, e.g., all floating point properties in a uniform way, there is a `FloatingPointPropertyInterface` that derives from `AbstractValueProperty`. 

[[views/class_diagram_1.png|alt=class_diagram_1]]

TODO: add description

[[views/class_diagram_2.png|alt=class_diagram_2]]

