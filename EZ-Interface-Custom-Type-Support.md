The EZ Interface provides built-in support for converting properly specified option and operand values to all C/C++ fundamental types as well as `std::basic_string<>`. The EZ Interface mechanism that achieves this will also automatically work for custom types with the appropriate support code. Generally speaking, given a string containing the operand or the argument to an option, conversion to a concrete type will succeed if `operator>>()` and `operator<<()` (or it's CharT specializations) succeeds for some type `T`. That is, given:

```C++
struct user_def {...}

template<typename CharT>
std::istream & operator>>(std::basic_istream<CharT> &is, user_def &val) {...}
template<typename CharT>
std::ostream & operator<<(std::basic_ostream<CharT> &os, user_def &val) {...}

user_def implicit_user_def_value(...)

co::options_group grp{
  // accepts --foo <arg> or -f <arg> The mapped value is a float
  co::make_option("foo,f",co::value<float>(), 
    "Description of option that requires a float argument"),
  co::make_option("bar,b",co::value<user_def>().implicit(implicit_user_def_value), 
    "Description of option that requires user defined argument syntax"),
};
```

Then:

```bash
> example --foo 1.234  # success
> example --foo onePointTwoThreeFour  # failure
> example --bar blah  # succeeds if 'blah' can be converted to user_def
> example --help
usage: example
  --foo <arg>
  --bar <arg=[converted value of user_def]>
```

At this time, there is no EZ Interface support for per-use stream customization via manipulators. For example, obtaining an integer from an octal string (normally via `std::oct`). If this behavior is needed, simply use the `cmd_options::convert_value<>` specialization described in the next section.

Conversion from the user-defined type to a string is needed in the EZ Interface for translating an implicit value during help formatting.

### Conversion via `operator>>` and `operator<<`

There are two supported ways to convert between a string and user-defined type. The first is through `operator>>` and `operator<<`. For this to succeed, an `operator>>` and `operator<<` declaration that is appropriately specialized for your custom type must be visible and available for calling by the library. If there is a desire to support different character sets, then the declaration and implementation also needs to account for a templatized character type. For example:

```C++
namespace my_namespace {

/* Define a completely non-sensical class. */
struct user_def {};

}

template<typename CharT>
inline std::basic_istream<CharT> & 
operator>>(std::basic_istream<CharT> &in, my_namespace::user_def &rhs)
{
  // convert the ENTIRE contents of 'in' to 'rhs'

  return in;
}

template<typename CharT>
inline std::basic_ostream<CharT> & 
operator<<(std::basic_ostream<CharT> &in, my_namespace::user_def &rhs)
{
  // convert 'res' into a string and output it to 'in'

  return in;
}
```

In this example, notice that `operator>>` and `operator<<` are not part of `my_namespace`. This is not strictly required but a call to these functions deep from within the `cmd_options` namespace must be visible for compiler specialization.

Another important point during conversion from a string to the user-defined type is that the _entire_ contents of the input stream should be consumed--including whitespace. This is not the same as consuming all content and then ignoring some aspects. This is a easy source of error. For example, suppose you are defining a custom `WordInt` type that is populated with an English phrase of the number: "one hundred fifty two". Parsing and ignoring the intermediate whitespace is perfectly fine but conversion should fail on the phrase "one hundred fifty two blah blah blah". This seems obvious but recall that `operator>>` skips whitespace and many of C++'s Standard Template Library numeric conversion functions stop parsing the given string when it encounters the first non-numeric value.

### Conversion by specializing `cmd_options::convert_value<>`

Sometimes, specializing `operator>>` is not desired. This can be because it is already specialized for other purposes, because there is no need to enlist the services of STL streams, or because you need to add IO manipulators to the STL stream. Another mechanism supported by the EZ Interface to convert between a string and a user-defined type is by specializing the `cmd_options::convert_value<>` structure. This structure specialization must include a `from_string` and a `to_string` static method that actually converts back and forth between a string and the user defined structure.

```C++
template<>
struct co::convert_value<your_userdef_type> {
  template<typename CharT>
  static your_userdef_type from_string(const basic_string<CharT> &str)
  {
    // convert and return a new your_userdef_type
  }

  template<typename CharT>
  static void to_string(basic_string<CharT> &str, const your_userdef_type &val)
  {
    // convert your your_userdef_type to a string and copy it to str
  }
};
```

Like `operator>>` specializing co::convert_value<> is not strictly required to be in any particular namespace but calling one of the functions deep from within the `cmd_options` namespace must be visible for compiler specialization. Templated version of the conversion functions are also strictly not required if you don't need to support multiple character types.

Also like `operator>>`, the conversion function should consume all of the given string in the case of `from_string`.

The default version of `co::convert_value<>` simply calls `operator>>` and `operator<<` and you can use this fact to inject stream manipulators if desired. For example:

```C++
template<>
struct convert_value<int> {
  template<typename CharT>
  static int from_string(const std::basic_string<CharT> &str)
  {
    typedef std::basic_istringstream<CharT> istream_type;

    int _val;
    istream_type in(str); 
    in >> std::hex >> _val; // customize with IO manipulators
    if(!in || in.peek() != istream_type::traits_type::eof())
      throw std::invalid_argument( ... );

    return _val;
  }
```

If your application intends to support other character types, ensure that the conversion is valid for each.

### Conversion using the Advanced Interface

If conversion to and from a user defined type using the previous two methods are not possible or is inconvenient, simply switch to the [Advanced Interface](Value-Conversion). By setting the `make_value` field of the `options_description` to the appropriate function object, conversion can be as complex as needed.

```C++
template<typename CharT>
co::any your_userdef_type_from_string(const std::basic_string<CharT> &mapped_key, 
  std::size_t posn, std::size_t argh, const std::basic_string<CharT> &value, 
  const co::basic_variable_map<CharT> &vm)
{
  // mapped_key is the key that the result will be stored in the variable_map
  // posn is just the current option or operand in the parse
  // argn is the current argument number in the parse (operand or option)
  // value is the string that should be converted to a value of the userdef_type
  // vm is the current state of the variable_map.

  // once the 'value' argument has been converted, return the new userdef_type 
  // object in a co::any object.
}

...
co::basic_options_description<char> desc;  // AKA co::options_description
desc.make_value = your_userdef_type_from_string<char>;
...
```

For a full discussion on the `make_value` field in `options_description` see [Advanced Interface, Value Conversion](Value-Conversion).

[Previous: Defining Constraints](Defining-EZ-Interface-Constraints) | [Next: Help Formatting](EZ-Interface-Help-Formatting)