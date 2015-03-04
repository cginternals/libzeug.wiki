Starting point is the `PropertyGroup` class or – if you also want to make functions reflective – `Object`. Inherit from one of it and you are ready to start.

### 1. Adding properties
The easiest way to add properties to your `PropertyGroup` is to use one of the `addProperty()` convenience methods.

```C++
using namespace reflectionzeug;

enum class MyEnum : char { Value1, Value2, Value3 };

class MyObject : public Object
{
public:
    MyObject();

    int intValue() const;
    void setIntValue(const int & value);

    MyEnum enumValue() const;
    void setEnumValue(MyEnum value);

    float floatArrayAt(size_t i) const;
    void setFloatArrayAt(size_t i, float element);

private:
    int m_intValue;
    MyEnum m_enumValue;
    std::array<float, 3> m_floatArray;
    bool m_boolValue;
};

MyObject::MyObject()
:   Object{std::string("my_object")}
,   m_intValue{-13}
,   m_enumValue{MyEnum::Value1}
,   m_floatArray{0.5f, 1.0f, 0.3f}
,   m_boolValue{true}
{
    // Register properties with accessors ...
    addProperty<int>(
        "int_value", this,
        &MyObject::intValue,
        &MyObject::setIntValue);

    addProperty<MyEnum>(
        "enum_value", this,
        &MyObject::enumValue,
        &MyObject::setEnumValue);

    // Array properties have different accessor interfaces
    addProperty<std::array<float, 3>>(
        "float_array", this,
        &MyObject::floatArrayAt,
        &MyObject::setFloatArrayAt);

    // Because `PropertyGroup` inherits from `AbstractProperty` as well,
    // you can nest them and thus create hierarchies.
    auto subGroup = addGroup("sub_group");

    // Create your property elsewhere, e.g., via lambdas.
    auto boolProperty = new Property<bool>("bool_value",
        [this]() { return m_boolValue; },
        [this](bool value) { m_boolValue = value; });

    subGroup->addProperty(boolProperty);
}
```

### 2. Accessing properties
Once the properties are registered, they can be accessed in many different ways.

```C++
auto object = MyObject{};

// Access its value directly.
auto intValue = object.value<int>("int_value");
intValue += 10;
object.setValue<int>("int_value", intValue);

// Retrieve a generic AbstractProperty.
AbstractProperty * enumProperty = object.property("enum_value");

// Access a nested property.
Property<bool> * floatProperty = object.property<bool>("sub_group/bool_value");
```

`PropertyGroup`s preserve the order in which the properties were added, so they can be accessed by indices.

```C++
auto object = MyObject{};

AbstractProperty * property = object.at(1);
std::cout << property->name() << std::endl; // >> "enum_value"
```

### 3. Iterating through properties
There are `std::function`-based iterator functions to loop through all properties, all value properties, all groups or all collections (`PropertyGroup`s or `std::array` properties). These methods are not recursive.

```C++
auto object = MyObject{};

object.forEach([] (AbstractProperty & property)
    {
        std::cout << property.name() << std::endl;
    });
// >> "int_value" \n "enum_value" \n "float_array" \n "sub_group" \n

object.forEachValue([] (AbstractValueProperty & property)
    {
        std::cout << property.toString() << std::endl;
    });
// >> -13 \n Value1 \n (0.5, 1, 0.3) \n
```

___

To learn more about property management, have a look at [PropertyGroup.h](https://github.com/hpicgs/libzeug/blob/master/source/reflectionzeug/include/reflectionzeug/PropertyGroup.h).