The EZ Interface provides built-in support for converting properly specified option and operand values to all C/C++ fundamental types as well as `std::basic_string<>`. The EZ Interface mechanism that achieves this will also automatically work for custom types. Generally speaking, given a string containing the operand or the argument to an option, conversion to a concrete type will succeed if `operator>>(std::stream &, T &)` (or it's CharT specializations) succeeds for some type `T`. That is, given:

```C++
struct user_def {...}

std::stream & operator>>(std::stream &is, user_def &val) {...}

co::options_group grp{
  // accepts --foo <arg> or -f <arg> The mapped value is a float
  co::make_option("foo,f",co::value<float>(), 
    "Description of option that requires a float argument"),
  co::make_option("bar,b",co::value<user_def>(), 
    "Description of option that requires user defined argument syntax"),
};
```

Then:

```bash
> example --foo 1.234  # success
> example --foo onePointTwoThreeFour  # failure
> example --bar blah  # succeeds if 'blah' can be converted to user_def
```

At this time, there is no EZ Interface support for per-use stream customization via manipulators. For example, obtaining an integer from an octal string (normally via `std::oct`). If is fairly trivial to drop into the advanced interface to achieve this however.

