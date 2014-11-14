The base class of all properties is `AbstractProperty`, which has two subclasses: `AbstractValueProperty`, whose subclasses store single values, and `AbstractPropertyCollection`, whose subclasses are property collections, which consist of multiple properties. 

The most important property collection is `PropertyGroup`, which stores arbitrary properties in a map using their names as the keys. The other type of property collection are array properties, which are instantiations of the `ArrayProperty` template. While they store an `std::array` of any type and length, they also manage a list of properties for each single value. Array properties inherit from both `AbstractValueProperty` and `AbstractPropertyCollection`.
 
In order to access, e.g., all floating point properties in a uniform way, there is a `FloatingPointPropertyInterface` that derives from `AbstractValueProperty`. 

[[views/class_diagram_1.png|alt=class_diagram_1]]
[show full size capture](views/class_diagram_1.png)

The storage of actual values is implemented in the `ValueProperty` template. It is a mixin, which means it can inherit from any class. However, its superclass must be derived from `AbstractValueProperty`. As a result, properties that conform to a specific trait, e.g., “is floating point”, can inherit from the `FloatingPointPropertyInterface`, so that they can be accessed uniformly. The additional interface is then implemented in a subclass, or subclasses respectively. 

[[views/class_diagram_2.png|alt=class_diagram_2]]
[show full size capture](views/class_diagram_2.png)

Finally, all property specializations are aggregated within the `Property` template. This is done via template specialization as well as SFINAE ([Substitution failure is not an error](http://en.wikibooks.org/wiki/More_C%2B%2B_Idioms/SFINAE)) and is best understood by looking at the [source code](https://github.com/hpicgs/libzeug/blob/master/source/reflectionzeug/include/reflectionzeug/Property.h).
