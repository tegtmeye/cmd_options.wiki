### File

```
#include <cmd_options/flag.h>
```

### External Dependencies

None

### Example

GCC and other compilers often use a non-POSIX, non-GNU-extended syntax for flags. Options with this syntax always begin with `-f` and are additionally prepended with `no-` to mean the negation. For example, `-fXXX` means the `XXX` option is true whereby `-fno-XXX` means the `XXX` option is false. A real world example found in llvm is:

```bash
> clang --help

USAGE: clang [options] <inputs>

OPTIONS:
...
  -fcxx-exceptions        Enable C++ exceptions
...
  -fno-rtti               Disable generation of rtti information
...
```

### Syntax Rules

1. '-fno-' style options are generally flags. Most uses of this option syntax intend them to be used as a flag--meaning true or false depending on whether or not `no-` is used. 

1. The `-f` prefix is not really part of the option. That is to say, there doesn't appear to be instances of `-ffoo` and `--foo` being separate options. 

1. `-ffoo` is a valid option but `--foo` is not.

### Usage

Synopsis

```C++
co::basic_option_description<CharT>
make_f_flag(const std::basic_string<CharT> &opt_spec,
  const std::basic_string<CharT> &ext_desc, bool negative_form = false,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());

// hidden version of the above
template<typename T, typename CharT>
co::basic_option_description<CharT>
make_hidden_f_flag(const std::basic_string<CharT> &opt_spec,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());


// The following are specializations to allow string literals
template<typename T, typename CharT>
co::basic_option_description<CharT>
make_f_flag(const std::basic_string<CharT> &opt_spec,
  const std::basic_string<CharT> &ext_desc,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());

template<typename T, typename CharT>
inline co::basic_option_description<CharT>
make_f_flag(const CharT *opt_spec, const CharT *ext_desc,
  bool negative_form = false,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());

template<typename T, typename CharT>
inline co::basic_option_description<CharT>
make_f_flag(const CharT *opt_spec, const CharT *ext_desc,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());

template<typename T, typename CharT>
inline co::basic_option_description<CharT>
make_f_flag(const CharT *opt_spec, const std::basic_string<CharT> &ext_desc,
  bool negative_form = false,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());

template<typename T, typename CharT>
inline co::basic_option_description<CharT>
make_f_flag(const CharT *opt_spec, const std::basic_string<CharT> &ext_desc,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());

template<typename T, typename CharT>
inline co::basic_option_description<CharT>
make_f_flag(const std::basic_string<CharT> &opt_spec, const CharT *ext_desc,
  bool negative_form = false,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());

template<typename T, typename CharT>
inline co::basic_option_description<CharT>
make_f_flag(const std::basic_string<CharT> &opt_spec, const CharT *ext_desc,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());


template<typename T, typename CharT>
inline co::basic_option_description<CharT>
make_hidden_f_flag(const CharT *opt_spec,
  const co::basic_constraint<CharT> &cnts = co::basic_constraint<CharT>());
```

Where:

  * `T` is the type to store the result in. There must be a valid conversion between the character string `1` or `0` to this type. See [Custom Type Support](Custom-Type-Support).
  * `opt_spec` is of the form `long_name,[mapped_key]`. For example, given `foo,foo_key`, the option will be `-ffoo` or `-fno-foo` and the value will be stored in the `variable_map` under `foo_key`. The `mapped_key` is optional and if not given, the stored key will be the `long_name`.
  * `ext_desc` is the human-readable extended description of this option if not using the hidden form.
  * `negative_form` indicates whether or not the negative version should be used during formatted output.
  * `cnts` a `basic_constraint` object describing constraints on this option's usage. See [Option Constraints](Defining-Options#constraints).

### Implementation

There are several ways of achieving this behavior but attempting to do so illustrates the different corner cases of how this syntax can be invalid. There are also other variations of this syntax that will be discussed at the end.

A custom unpack function is provided that recognizes the `-f`, determines if `no-` is also provided and associates the remaining option string contents with the `option_pack.raw_key`. The `option.pack.value` is set to `1` or `0` depending on the presence of `no-`. The remainder of the `option_description` is set to accept the `raw_key` and act appropriately. The resulting value stored in the `variable_map` is an `any` object determined by the given template type.