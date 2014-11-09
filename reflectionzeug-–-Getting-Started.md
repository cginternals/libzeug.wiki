Starting point is the `PropertyGroup` class or – if you also want to make functions reflective – `Object`. Inherit from one of it and you are ready to start.

### 1. Adding properties
The easiest way to add properties to your `PropertyGroup` is to use one of the `addProperty()` convenience methods.

```C++
using namespace reflectionzeug;

class MyObject : public Object
{
public:
    MyObject();
    short getter() const;
    void setter(short value);

private:
   short short_value;
};

MyObject::MyObject()
:   short_value(-13)
{
    // Create properties with accessors ...
    addProperty<short>(
        "short_value", this, 
        &MyObject::getter, 
        &MyObject::setter);

    // ... or with a value. The value will be stored inside the property.
    addProperty<bool>("bool_value", true);

    // Because `PropertyGroup` inherits from `AbstractProperty` as well, 
    // you can nest them and thus create hierarchies.
    PropertyGroup * subGroup = addGroup("sub_group");
    
    // Create your property elsewhere.
    auto * floatProperty = new Property<float>("float_value", 0.32f);
    subGroup->addProperty(floatProperty);
}
```

### 2. Accessing properties
Once the properties are registered, they can be accessed in many different ways.

```C++
MyObject object;

// Access their value directly.
short short_value = object.value<short>("short_value");
short_value += 10;
object.setValue<short>("short_value");

// Retrieve a generic AbstractProperty.
AbstractProperty * boolProperty = object.property("bool_value");

// Access a nested property.
Property<float> * floatProperty = object.property<float>("sub_group/float_value");
```

`PropertyGroup`s preserve the order in which the properties were added, so they can be accessed by indeces.

```C++
MyObject object;

AbstractProperty * property = object.at(1);
std::cout << property.name(); // >> "bool_property"
```

### 3. Iterating through properties
There are `std::function`-based iterator functions to loop through all properties, all value properties, all groups or all collections (`PropertyGroup`s or `std::array` properties). These methods are not recursive.

```C++
MyObject object;

object.forEach([] (AbstractProperty & property) 
    { 
        std::cout << property.name() << std::endl; 
    });
// >> "short_value" \n "bool_value" \n "sub_group" \n

object.forEachValue([] (AbstractValueProperty & property) 
    { 
        std::cout << property.toString() << std::endl 
    });
// >> -13 \n true \n
```

___

To learn more about property management, have a look at [PropertyGroup.h](https://github.com/hpicgs/libzeug/blob/master/source/reflectionzeug/include/reflectionzeug/PropertyGroup.h).