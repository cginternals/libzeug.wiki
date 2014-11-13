### Adding a single specialization

If you want to add a custom type, which you implemented yourself, and you don't want it to implement any interface, then, because any not explicitly specialized property inherits from [`ClassProperty`](https://github.com/hpicgs/libzeug/blob/master/source/reflectionzeug/include/reflectionzeug/ClassProperty.h), you can just adapt your class so that it complies to the following implicit interface:

``` C++
class YourClass
{
public:
   std::string toString();
   static YourClass fromString(std::string string, bool * ok);
};
```

However, let's assume that you have a project using Qt and you want to create a specialization for `QColor` that implements the `ColorPropertyInterface`, you will have to do the following steps to achieve that:

1. Create a new class that inherits from `ValueProperty`, and pass `QColor` and `ColorPropertyInterface` as template arguments.
2. Forward its constructor.
3. Complete the `AbstractValueProperty` interface, i.e., implement `toString()` and `fromString()`.
4. Implement the `ColorPropertyInterface`.
5. Specialize the `PropertyClass` template.

```C++
#include <QColor>
#include <reflectionzeug/Property.h>

using namespace reflectionzeug;

class QColorProperty : 
   public ValueProperty<QColor, ColorPropertyInterface>
{
public:
   template <typename... Arguments>
   QColorProperty(Arguments&&... args)
   :   ValueProperty<QColor, ColorPropertyInterface>(std::forward<Arguments>(args)...)
   {
   }

   std::string toString() const
   {
       return this->value().name(QColor::HexArgb);
   }

   bool fromString(const std::string & string)
   {
       QColor value;
       QColor value.setNamedColor(QString::fromStdString(string));
    
       if (!value.isValid())
           return false;
    
       this->setValue(value);
       return true;
   }

   Color toColor() const
   {
       QColor color = this->value();
       return Color(
           color.red(), 
           color.green(), 
           color.blue(), 
           color.alpha());
   }

   bool fromColor(const Color & color)
   {
       this->setValue(QColor(
           color.red(), 
           color.green(), 
           color.blue(), 
           color.alpha()));
       return true;
   }
};


namespace reflectionzeug
{

template <>
struct PropertyClass<QColor>
{
    using Type = QColorProperty;
}

} // namespace reflectionzeug
```

### Adding a group of specializations

Let's assume you have `FixedString` template class, which takes the number of characters as template argument, and you want to add property specializations for instantiations of it that implement the `StringPropertyInterface`.

1. Create a new template class that takes a type as parameter and derive it from `ValueProperty`. Pass the template type  and `StringPropertyInterface` as template arguments.
2. Forward its constructor.
3. Complete the `AbstractValueProperty` interface, i.e., implement `toString()` and `fromString()`.
4. Implement the `StringPropertyInterface`. (Nothing to do because it doesn't declare any extra methods.)
5. Define a type trait for `FixedString`. (See the [type trait docs](http://www.cplusplus.com/reference/type_traits/) for help and [specialization_helpers.h](https://github.com/hpicgs/libzeug/blob/master/source/reflectionzeug/include/reflectionzeug/specialization_helpers.h) for more examples)
6. Specialize the `PropertyClass` template using [SFINAE](http://en.wikibooks.org/wiki/More_C%2B%2B_Idioms/SFINAE).

```C++
#include <array>
#include <reflectionzeug/Property.h>

using namespace reflectionzeug;

template <size_t Size>
class FixedString
{
    static FixedString<Size> fromString(const std::string & string, bool * ok);

public:
    FixedString();    
    FixedString(const std::array<char, Size> & array);

    std::string toString() const;
    
private:
    std::array<char, Size> m_array;
};

template <typename Type>
class FixedStringProperty : 
    public ValueProperty<Type, StringPropertyInterface>
{
public:
   template <typename... Arguments>
   FixedStringProperty(Arguments&&... args)
   :   ValueProperty<Type, StringPropertyInterface>(std::forward<Arguments>(args)...)
   {
   }

   std::string toString() const
   {
       return this->value().toString();
   }

   bool fromString(const std::string & string)
   {
       bool ok;
       Type value = Type::fromString(string, &ok);

       if (!ok)
           return false;
    
       this->setValue(value);
       return true;
   }
};

namespace 
{

template <typename Type>
struct isFixedString : public std::false_type {};

template <size_t N>
struct isFixedString <FixedString<N>> : public std::true_type {};

} // namespace

namespace reflectionzeug
{

template <typename Type>
struct PropertyClass<Type, EnableIf<isFixedString<Type>>>
{
    using Type = FixedStringProperty<Type>;
};

} // namespace reflectionzeug

```