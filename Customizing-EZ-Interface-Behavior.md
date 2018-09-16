The EZ Interface includes several convenience functions that are used to appropriately populate the various Advanced Interface `co::option_description` fields to provide the EZ Interface functionality. Each of these functions are exposed and freely available for use by library clients when wishing to only use portions of the EZ Interface.

### POSIX Portable Character Set

POSIX-conforming options require that the name only contain characters from the POSIX [portable character set](https://en.wikipedia.org/wiki/Portable_character_set). The EZ Interface checks that option names conform to this requirement and expose a convenience predicate for client use:

```C++
template<typename CharT>
inline bool is_portable(CharT c)
{
  return (c == 0x00) || (c >= 0x07 && c <= 0x0D) || (c >= 0x20 && c < 0x7F);
}
```

This predicate can be used to check the conformity of a string by:

```C++
std::basic_string<CharT> option_name;

assert(std::all_of(option_name.begin(), option_name.end(),is_portable<CharT>));
```

### Splitting an Option-spec String

The EZ Interface uses _option-spec_ strings to define long and short names, and mapped keys. These are strings of the form: `long_opt[delim]short_opt[delim]mapped_key` where `long_opt` indicates the long option, `short_opt` indicates the short option, `mapped_key` indicates the key used in the resulting `variable_map`, and `delim` is a single character that separates these fields. All fields are optional but no two fields can appear adjacent to each other without `delim`. The EZ Interface provides a convenience function to split this option string based on `delim` and return the result in a `std::array<std::basic_string<CharT>,3>` where each element is the `long_key` the `short_key` and the `mapped_key` respectively. If one was not provided in the option specification, the returned string is empty.

```C++
template<typename CharT>
inline std::array<std::basic_string<CharT>,3>
split_opt_spec(const std::basic_string<CharT> &str, CharT delim);
```

Where `str` is the option specification string and `delim` is the separating delimiter.

### Unpacking Functions

The library provides two unpacking function for client use.

#### POSIX-strict

The `unpack_posix` function unpacks arguments of the form:

`"-f", "-fabcde"`

if `uses_packed_flags` is `true` then:

`"-fabcde"` is equivalent to `"-f -a -b -c -d -e"`

otherwise

`"f"` is the key and `"abide"` is the value

```C++
template<bool uses_packed_flags, typename CharT>
basic_option_pack<CharT> unpack_posix(const std::basic_string<CharT> &str);
```

#### GNU-extended

The `unpack_GNU` GNU extension (long option) to POSIX argument syntax. Unpack arguments in the form:

POSIX:
if uses_packed_flags is true then:

`"-fabcde"` is equivalent to `"-f -a -b -c -d -e"`

otherwise

`"f"` is the key and `"abcde"` is the value

GNU:
`"--key"`
`"--key=value"`

where:

first form: `"key"` is the key and `""` is the value
second form: `"key"` is the key and `"value"` is the value

```C++
template<bool uses_packed_flags, typename CharT>
basic_option_pack<CharT> unpack_gnu(const std::basic_string<CharT> &str)
```

Simply set the `option_description.unpack_option` field to either `unpack_posix` or `unpack_gnu` as desired:

```C++
basic_option_description<CharT> desc;
desc.unpack_option = unpack_gnu<[true or false],CharT>;
```

### Setting the Default Option Spec

The EZ Interface uses a convenience function to set the appropriate unpacking function, `key_description`, and `mapped_key` based on the provided `opt_spec`. This function is available for use by client libraries. For information on the syntax of the `opt_spec` string, see [Defining Options](Defining-EZ-Interface-Options#opt_spec).

```C++
template<bool uses_packed_flags, typename CharT>
std::basic_string<CharT>
set_default_option_spec(const std::basic_string<CharT> &opt_spec, CharT delim,
  basic_option_description<CharT> &desc, bool hidden);
```

Results are stored in the provided `option_description` parameter `desc`.

The `opt_spec` string is the given option specification string. The `delim` parameter delimits the long, short, and mapped key substrings contained in `opt_spec`. The `opt_spec` and `delim` parameters are provided verbatim to the `split_opt_spec` convenience [function](#splitting-an-option-spec-string). Functionality regarding the long, short, and mapped key string is identical to default `make_option` EZ Interface function. If a long or a long and short option string is provided, the `desc.unpack_option` field is set to the `unpack_gnu` [unpack function](unpacking-functions). If just the short option string is used, the `desc.unpack_option` field is set to the `unpack_posix` [unpack function](unpacking-functions). If a mapped key string is not provided, the long option string is used as the mapped key string otherwise it is the short option string. The final mapped key string is returned in the `desc.mapped_key` field and is the function call return value.

If the `hidden` parameter is true, the provided `option_description` is configured to not participate in [help formatting](EZ-Interface-Help-Formatting) otherwise the `desc.key_description` field is set to the following value: `%?V{ <%V%?I{=%I}{}>}{}`.

If using the [Advanced Interface](Advanced-Interface), equivalent to:

```C++
option_description desc;

desc.unpack_option = /* unpack_posix or unpack_gnu */
desc.mapped_key = [](const string_type &_opt, std::size_t, std::size_t,
      const variable_map_type &) 
  {
    /* return appropriate mapped_key depending on opt_spec */
  };
if(!hidden) {
  desc.key_description = [](void) {
      return string_type("%?V{ <%V%?I{=%I}{}>}{}");
    };
}
```

The `uses_packed_flags` template value is passed directly to the resulting [unpack function](unpacking-functions).

### Setting the Default Operand Key

The EZ Interface uses a convenience function to set the appropriate operand key and the operands position and argument location if applicable. This function is available for use by client libraries. For information on appropriately configuring the position and argument number parameters see the `at_position` and `at_argument` methods in [Defining Operands](Defining-EZ-Interface-Operands#constraints).

```C++
template<typename CharT>
inline void set_default_operand_key(const std::basic_string<CharT> &key,
  int posn, int argn, basic_option_description<CharT> &desc)
```

The `desc.mapped_key` field is set to an internal function that returns `key` as the mapped key if the parsed operand's position and argument number equal `posn` and `argn` respectively unless `posn` and `argn` are less than zero.

If using the [Advanced Interface](Advanced-Interface), equivalent to:

```C++
option_description desc;

// posn and argn are integers and the position and argument constraints or -1 for any
if(posn >= 0 || argn >= 0) {
  desc.mapped_key = [=](const string_type &, std::size_t _posn,
    std::size_t _argn, const variable_map_type &)
  {
    if((posn<0 || posn == _posn) && (argn<0 || argn == _argn))
      return std::make_pair(true,key);
    return std::make_pair(false,std::basic_string<CharT>());
  };
}
else {
  desc.mapped_key = [=](const string_type &, std::size_t, std::size_t,
    const variable_map_type &)
  {
    return std::make_pair(true,key);
  };
}
```


### Value description

All EZ Interface operations that extract a value from the argument or operand string use the `basic_value` type to specify the details of the conversion. Client applications are free to use this type as needed.

```C++
template<typename T, typename CharT>
class basic_value {
  public:
    typedef T value_type;

    basic_value(void) = default;
    basic_value(T *_val);
    basic_value(const std::function<void(const T &)> &callback);

    const std::function<void(const T &)> & callback(void) const;

    std::shared_ptr<value_type> implicit(void) const;
    const basic_value<T,CharT> & implicit(const T &val);

    const std::basic_string<CharT> description(void) const;
    basic_value<T,CharT> & description(const std::basic_string<CharT> &str);
};

template<typename T>
using value = basic_value<T,char>;

template<typename T>
using wvalue = basic_value<T,wchar_t>;

template<typename T>
using value16 = basic_value<T,char16_t>;

template<typename T>
using value32 = basic_value<T,char32_t>;
```

### Setting the Default Option Value

The EZ Interface uses a convenience function to set the appropriate option value conversion functionality if an argument is optional or required. This function is available for use by client libraries. For information on appropriately configuring the `value` parameter see, see [Defining Options](Defining-EZ-Interface-Options#value).

```C++
template<typename T, typename CharT>
inline void set_default_option_value(const basic_value<T,CharT> &val,
  basic_option_description<CharT> &desc);
```

Results are stored in the provided `option_description` parameter `desc`.

Conversion is provided by setting the `desc.make_value` field to an internal function that calls `convert_value<T>::from_string();` The result of this conversion is provided as a parameter to the `value` callback if provided. Likewise, the `desc.make_implicit_value` is set to an internal function that returns the implicit value stored in `val` if provided. Implicit value description is provided by an internal function that calls `convert_value<T>::to_string();` See [custom type support](EZ-Interface-Custom-Type-Support#conversion-by-specializing-cmd_optionsconvert_value) for information on `convert_value<>`.

If using the [Advanced Interface](Advanced-Interface), equivalent to:

```C++
option_description desc;

if(!val.description().empty()) {
  desc.value_description = [=](void) -> string_type {
    return val.description();
  };
}

if(val.implicit()) {
  desc.make_implicit_value = [=](const string_type &,
    const variable_map_type &)
  {
    if(val.callback())
      val.callback()(*(val.implicit()));

    return any(*(val.implicit()));
  };
  desc.implicit_value_description = [=](void) {
    string_type str;
    convert_value<T>::to_string(str,*(val.implicit()));
    return str;
  };
}

desc.make_value = [=](const string_type &, std::size_t posn, std::size_t argn,
  const string_type &in_val, const variable_map_type &)
{
  try {
    const T &result = convert_value<T>::from_string(in_val);

    if(val.callback())
      val.callback()(result);

    return any(result);
  }
  catch (...) {
    std::throw_with_nested(invalid_argument_error{posn,argn});
  }

  return any(); // should never get here, used to avoid compiler warnings
};

```



### Setting the Default Operand Value

The EZ Interface uses a convenience function to set the appropriate operand value conversion functionality. This function is available for use by client libraries. For information on appropriately configuring the `value` parameter see, see [Defining Operands](Defining-EZ-Interface-Operands#value).

```C++
template<typename T, typename CharT>
inline void set_default_operand_value(const basic_value<T,CharT> &val,
  basic_option_description<CharT> &desc);
```

Conversion is provided by setting the `desc.make_value` field to an internal function that calls `convert_value<T>::from_string();` The result of this conversion is provided as a parameter to the `value` callback if provided. Likewise, the `desc.make_implicit_value` is set to an internal function that returns the implicit value stored in `val` if provided. No description fields are set as operands do not participate in help formatting. See [custom type support](EZ-Interface-Custom-Type-Support#conversion-by-specializing-cmd_optionsconvert_value) for information on `convert_value<>`.

If using the [Advanced Interface](Advanced-Interface), equivalent to:

```C++
option_description desc;

if(val.implicit()) {
  desc.make_value = [=](const string_type &, std::size_t, std::size_t,
  const string_type &, const variable_map_type &)
  {
    if(val.callback())
      val.callback()(*(val.implicit()));

    return any(*(val.implicit()));
  };
}
else {
  desc.make_value = [=](const string_type &, std::size_t posn,
    std::size_t argn, const string_type &in_val, const variable_map_type &)
  {
    try {
      const T &result = convert_value<T>::from_string(in_val);

      if(val.callback())
        val.callback()(result);

      return any(result);
    }
    catch (...) {
      std::throw_with_nested(invalid_argument_error{posn,argn});
    }

    return any(); // should never get here, used to avoid compiler warnings
  };
}
```


### Constraints description

All EZ Interface operations involving constraints use the `basic_constraint` type. Client applications are free to use this type as needed.

```C++
template<typename CharT>
class basic_constraint {
  public:
    typedef std::basic_string<CharT> string_type;

    int at_position(void) const;

    /*
     Negative indicates no constraint
    */
    basic_constraint<CharT> & at_position(int n);

    int at_argument(void) const;

    /*
     Negative indicates no constraint
    */
    basic_constraint<CharT> & at_argument(int n);

    std::size_t min_occurrence(void) const;

    std::size_t max_occurrence(void) const;

    /*
     Constrain the number of occurrences to exactly \c n
    */
    basic_constraint<CharT> & occurrences(std::size_t n);

    /*
     Constrain the number of occurrences to between \c n and \c m

     assert \c must be smaller than \m
    */
    basic_constraint<CharT> & occurrences(std::size_t n, std::size_t m);

    const std::vector<string_type> & mutually_exclusive(void) const;

    basic_constraint<CharT> &
    mutually_exclusive(const std::vector<string_type> &mapped_key_vec);

    const std::vector<string_type> & mutually_inclusive(void) const;

    basic_constraint<CharT> &
    mutually_inclusive(const std::vector<string_type> &mapped_key_vec);
};

typedef basic_constraint<char> constrain;
typedef basic_constraint<wchar_t> wconstrain;
```


### Setting the Default Constraints

The EZ Interface uses a convenience function to set the appropriate constraints for both options and operands. This function is available for use by client libraries. For information on appropriately configuring the `constraint` parameter see [Defining Options](Defining-EZ-Interface-Options#constraints) or [Defining Operands](Defining-EZ-Interface-Operands#constraints).

```C++
template<typename CharT>
void set_default_constraints(const basic_constraint<CharT> &cnts,
  basic_option_description<CharT> &desc,
  const std::basic_string<CharT> &mapped_key);
```

The `desc.finalize` field is set to an internal function that evaluates the number of occurrences and mutual (in)exclusivity of the `mapped_key` in the provided `variable_map` throwing `occurrence_error`, `mutually_inclusive_error`, and `mutually_exclusive_error` respectively if violated.

If using the [Advanced Interface](Advanced-Interface), equivalent to:

```C++
option_description desc;

desc.finalize = [=](const basic_variable_map<CharT> &vm) {
  std::size_t occurrances = vm.count(mapped_key);
  if(occurrances > cnts.max_occurrence() || occurrances < cnts.min_occurrence()) {
    throw occurrence_error(mapped_key,cnts._min,cnts._max,
      occurrances);
  }

  if(occurrances) {
    for(auto &exclusive_key : cnts.mutually_exclusive()) {
      if(vm.count(exclusive_key) != 0)
        throw mutually_exclusive_error(mapped_key,exclusive_key);
    }

    for(auto &inclusive_key : cnts.mutually_inclusive()) {
      if(vm.count(inclusive_key) == 0)
        throw mutually_inclusive_error(mapped_key,inclusive_key);
    }
  }
};
```