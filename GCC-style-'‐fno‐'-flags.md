### File

```
#include <cmd_options/f_flag.h>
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

1. The `-f` prefix is not part of the option. That is to say, `-ffoo` and GNU Extended Syntax `--ffoo` is not he same thing. 

1. `-ffoo` is a valid option but `--foo` is not.

### Synopsis


```C++
namespace cmd_options {
namespace alt {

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

}
}
```


Where:

  * `T` is the type to store the result in. There must be a valid conversion between the character string `1` or `0` to this type. See [Custom Type Support](Custom-Type-Support).
  * `opt_spec` is of the form `long_name,[mapped_key]`. For example, given `foo,foo_key`, the option will be `-ffoo` or `-fno-foo` and the value will be stored in the `variable_map` under `foo_key`. The `mapped_key` is optional and if not given, the stored key will be the `long_name`.
  * `ext_desc` is the human-readable extended description of this option if not using the hidden form.
  * `negative_form` indicates whether or not the negative version should be used during formatted output.
  * `cnts` a `basic_constraint` object describing constraints on this option's usage. See [Option Constraints](Defining-Options#constraints).

### Usage

```C++
namespace alt = cmd_options::alt;

co::options_group gap{
  // accepts -ffoo zero or one times
  co_alt::make_f_flag<std::string>("foo,foo_key","foo flag",
    co::constrain().occurrences(0,1)),

  // accepts -fbar zero or one times, formatting will
  // show this as -fno-bar
  co_alt::make_f_flag<bool>("bar","negative bar flag",true,
    co::constrain().occurrences(0,1)),

  // accepts -fbaz zero or one times
  co_alt::make_hidden_f_flag<char>("baz,baz_key",
    co::constrain().occurrences(0,1))
};

int main (int argc, char *argv[])
{
  namespace co = cmd_options;

  co::option_group grp{...}; // as above

  co::variable_map vm = co::parse_arguments(argv+1,argv+argc,desc);

  if(vm.count("help")) {
    std::cout << co::to_string(desc) << "\n";
    return 0;
  }

  auto range = vm.equal_range("foo");
  if(range.first != range.second) {
    std::cout << "foo value with the value of "
      << co::any_cast<std::string>((range.first)->second) << "\n";
  }

  range = vm.equal_range("bar");
  if(range.first != range.second) {
    std::cout << "bar value with the value of "
      << co::any_cast<bool>((range.first)->second) << "\n";
  }

  range = vm.equal_range("baz");
  if(range.first != range.second) {
    std::cout << "baz value with the value of "
      << co::any_cast<char>((range.first)->second) << "\n";
  }

  return 0;
}
```

Then for an executable 'f_flag':

```bash
> f_flag --help
  --help,-h               produce help message
  -ffoo                   foo flag
  -fno-bar                negative bar flag
> f_flag -ffoo -fno-bar
foo value with the value of 1
bar value with the value of 0
> f_flag -fno-foo -fbar
foo value with the value of 0
bar value with the value of 1
> f_flag -fblah
error: unknown_option_error
> f_flag --foo
error: unknown_option_error
```

### Implementation

There are several ways of achieving this behavior but attempting to do so illustrates the different corner cases of how this syntax can be invalid. There are also other variations of this syntax that will be discussed at the end.

A custom unpack function is provided that recognizes the `-f`, determines if `no-` is also provided and associates the remaining option string contents with the `option_pack.raw_key`. The `option.pack.value` is set to `1` or `0` depending on the presence of `no-`. The remainder of the `option_description` is set to accept the `raw_key` and act appropriately. The resulting value stored in the `variable_map` is an `any` object determined by the given template type.