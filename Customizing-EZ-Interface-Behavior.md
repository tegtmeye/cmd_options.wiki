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

This predicate can be used the conformity of a string by:

```C++
std::basic_string<CharT> option_name;

assert(std::all_of(option_name.begin(), option_name.end(),is_portable<CharT>));
```

### Splitting an Option-spec String

The EZ Interface uses _option-spec_ strings to define long and short names, and mapped keys. These are strings of the form: `long_opt[delim]short_opt[delim]mapped_key` where `long_opt` indicates the long option, `short_opt` indicates the short option, `mapped_key` indicates the key used in the resulting `variable_map`, and `delim` is a single character that separates these fields. All fields are optional but no two fields can appear adjacent to each other without `delim`. The EZ Interface provides a convenience function to split this option string based on `delim` and return the result in a `std::array<std::basic_string<CharT>,3>`.

```C++
template<typename CharT>
inline std::array<std::basic_string<CharT>,3>
split_opt_spec(const std::basic_string<CharT> &str, CharT delim);
```

Where `str` is the input string and `delim` is the separating delimiter.

### Unpacking Functions

The library provides two unpacking function for client use. A POSIX-strict and GNU-extended unpacking function.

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

The `uses_packed_flags` template value is passed directly to the resulting [unpack function](unpacking-functions).

### Setting the Default Option Value

The EZ Interface uses a convenience function to set the appropriate option value conversion functionality if an argument is optional or required. This function is available for use by client libraries. For information on appropriately configuring the `value` parameter see, see [Defining Options](Defining-EZ-Interface-Options#value).

```C++
template<typename T, typename CharT>
inline void set_default_option_value(const basic_value<T,CharT> &val,
  basic_option_description<CharT> &desc);
```

Results are stored in the provided `option_description` parameter `desc`.

Conversion is provided by setting the `desc.make_value` field to an internal function that calls `convert_value<T>::from_string();` The result of this conversion is provided as a parameter to the `value` callback if provided. Likewise, the `desc.make_implicit_value` is set to an internal function that returns the implicit value stored in `val` if provided. Implicit value description is provided by an internal function that calls `convert_value<T>::to_string();` See [custom type support](EZ-Interface-Custom-Type-Support#conversion-by-specializing-cmd_optionsconvert_value) for information on `convert_value<>`.


### Setting the Default Operand Value

The EZ Interface uses a convenience function to set the appropriate operand value conversion functionality. This function is available for use by client libraries. For information on appropriately configuring the `value` parameter see, see [Defining Options](Defining-EZ-Interface-Operands#value).

```C++
template<typename T, typename CharT>
inline void set_default_operand_value(const basic_value<T,CharT> &val,
  basic_option_description<CharT> &desc);
```

Conversion is provided by setting the `desc.make_value` field to an internal function that calls `convert_value<T>::from_string();` The result of this conversion is provided as a parameter to the `value` callback if provided. Likewise, the `desc.make_implicit_value` is set to an internal function that returns the implicit value stored in `val` if provided. No description fields are set as operands do not participate in help formatting. See [custom type support](EZ-Interface-Custom-Type-Support#conversion-by-specializing-cmd_optionsconvert_value) for information on `convert_value<>`.