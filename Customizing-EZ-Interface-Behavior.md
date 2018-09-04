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

The EZ Interface uses _option-spec_ string to define long and short names, and mapped keys. These are strings of the form: `long_opt[delim]short_opt[delim]mapped_key` where `long_opt` indicates the long option, `short_opt` indicates the short option, `mapped_key` indicates the key used in the resulting `variable_map`, and `denim` is a single character that separates these fields. All fields are optional but no two fields can appear adjacent to each other without `delim`. The EZ Interface provides a convenience function to split this option string based on `delim` and return the result in a `std::array<std::basic_string<CharT>,3>`.

```C++
template<typename CharT>
inline std::array<std::basic_string<CharT>,3>
split_opt_spec(const std::basic_string<CharT> &str, CharT delim);
```

Where `str` is the input string and `delim` is the separating delimiter.

### Specifying an Option's Key, Description, and mapped_key

