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
class PropertyClass<QColor>
{
    using Type = QColorProperty;
}

} // namespace reflectionzeug
```

### Adding a class of specializations

```C++
#include <array>
#include <reflectionzeug/Property.h>

using namespace reflectionzeug;
template <uint Size>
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


```