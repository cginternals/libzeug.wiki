The `Variant` class is a value type that can store just about every other type. It is currently used to provide additional information for properties and, to pass parameters to parameterized functions as well as a general way to interact with script values in `scriptzeug`.

### 1. Storing standard types

For the most common standard types, i.e., integral and floating point numbers, and strings, `Variant` offers constructors. 

```C++
auto intValue = Variant{-1};
auto ulongValue = Variant{2ul};
auto stringValue = Variant{"three"};
auto doubleValue = Variant{4.0};
```

### 2. Storing arbitrary types

For all other types, use the static template method `fromValue()`

```C++
auto colorValue = Variant::fromValue<Color>({255, 0, 0});

enum class Weather { Rainy, Foggy, Sunny };
auto weatherValue = Variant::fromValue<Weather>(Weather::Rainy);
```

### 3. Accessing

To obtain a copy of the stored value, call the template method `value()`. If you are unsure whether the `Variant` holds the assumed type, use the template method `hasType()`. Finally, to acquire a pointer to the value member stored inside, call `ptr()` with the desired type as template parameter.

```C++
auto variantValue = receiveVariant();

if (variant.isNull())
{
    // ToDo: should not have happened. deal with it.
}
else if (variant.hasType<Weather>())
{
    auto weatherValue = variant.value<Weather>();
    useWeatherValue(weatherValue);
}
else if (variant.hasType<Color>())
{
    auto colorValue = variant.ptr<Color>();
    color->setRed(127);
}
```

### 4. VariantArrays and VariantMaps

VariantArrays (std::vector<Variant>) and VariantMaps (std::map<std::string, Variant>) are first-class members of `Variant`. It implements a range of convenience methods to ease the creation of `Variant` hierarchies.

```C++
auto forecast = VariantMap{};
forecast.insert({"weather", Variant::fromValue(Weather::Sunny)});
forecast.insert({"sky_color", Variant::fromValue(Color{175, 226, 254})});

auto temperatureTrend = VariantArray{23, 25, 25, 24, 26, 25, 23, 19};
forecast.insert("temperature_trend", std::move(temperatureTrend));

auto variant = Variant(std::move(forecast));

if (variant.isMap())
{
    auto mapPtr = variant.toMap();
    // ToDo: handle data
}
```

### 5. Conversions

ToDo: insert text.
___
Examples assume the following includes and usings:
```C++
#include <relfectionzeug/Variant.h>
#include <reflectionzeug/Color.h>
using namespace reflectionzeug;
```