The Advance Interface is simply two structures that are configured appropriately to achieve the desired behavior. One structure is the returned value from an option unpack function and the other is the option (or operand) description itself. The final parse behavior simply depends on which hand how the fields are set. Client applications can configure the fields as desired so long as the pre- and post-conditions are maintained.


## `basic_option_pack`

Structure describing an unpacked argument returned from an [unpack function](#unpack_option). Its important to understand that this structure is intended to represent a the result of unpacking an argument, not the argument's semantic value. That is to say, the function that returns an object of this type should not determine if the _value_ of the option is valid, for example whether `--foo` is a valid option for this application, but rather whether or not the character sequence `--foo` is valid option syntax and can be decomposed into an option, packed options, and a value if so specified. The reason for an intermediate return value here is a byproduct of the many different ways that an option argument can be packed together. Having a single function that unpacks an option without actually determining if the option has a valid value for the current application removes the complexities of determining syntax validity from the code that determines its value validity.

The `basic_option_pack` type is defined as follows:

```C++
template<typename CharT>
struct basic_option_pack {
  typedef std::basic_string<CharT> string_type;
  typedef std::vector<string_type> packed_arg_seq;

  bool did_unpack;
  bool value_provided;
  string_type prefix;
  string_type raw_key;
  packed_arg_seq packed_arguments;
  string_type value;
};

typedef basic_option_pack<char> option_pack;
typedef basic_option_pack<wchar_t> woption_pack;
typedef basic_option_pack<char16_t> option_pack16;
typedef basic_option_pack<char32_t> option_pack32;
```

The elements represent the following

### `did_unpack`

A boolean value indicating that the structure contains the result of unpacking the given argument into its constitute properties. Reasons that this value would be set to false include an `option_description` that does not use this option syntax. For example, if an `option_description` has the `unpack_GNU` unpacking function set for a `--foo` option but the `-fno-bar` string was parsed.

### `value_provided`

A boolean value indicating that the option string contained a packed value. This is necessary because it is possible to explicitly provide an empty value. Examples of packed values include GNU long option syntax such as `--foo=bar`. Do not set `value_provided` to true if the option expects a later argument--only if it is provided as part of the given string.

### `prefix`

A string specifying the option prefix, ie '-' or '--' [deprecated]

### `raw_key`

A string containing the raw option key parsed in the option. This is not the same as the mapped key stored in the `variable_map`. Determining that is handled by `option_description.mapped_key`. For example, if the `unpack_GNU` unpacking function is set and `--foo` is provided, the `raw_key` is `foo`.

### `packed_arguments`

A vector of strings containing any remaining packed arguments if present. If the arguments require a prefix, they must be prepended to each argument otherwise it will be considered an operand argument. For example, if you wish to allow `-abcd` to be equivalent to `-a -b --cat=dog -d`, then the raw key is `a` and the packed options are: `{"-b","--cat=dog","-d"}`. An appropriate unpack method could add packed arguments for other reasons. For example, if `-b` always implies a hidden (deprecated)`--bar_old`, then `raw_key` is `b` and include `--bar_old` in the packed arguments;

### `value`

A string containing the value if present. For example, if the `unpack_GNU` unpacking function is set and `--foo=bar` is provided, the `value` is `bar`.


For example: here are some known ways that option arguments can be represented:

```
1) --foo bar    = long option, key=foo, value=bar
                : prefix = "--"
                : raw_key = "foo"
                : packed_arguments = ""
                : value = ""
                : value_provided = false.

2) --foo=bar    = long option, key=foo, value=bar
                : prefix = "--"
                : raw_key = "foo"
                : packed_arguments = ""
                : value = "bar"
                : value_provided = true

3) -foo bar     = long option, key=foo, value=bar
                : prefix = "-"
                : raw_key = "foo"
                : packed_arguments = ""
                : value = ""
                : value_provided = false

2) -foo=bar     = long option, key=foo, value=bar
                : prefix = "-"
                : raw_key = "foo"
                : packed_arguments = ""
                : value = "bar"
                : value_provided = true

5) -f bar       = short option, key=f, value=bar
                : prefix = "-"
                : raw_key = "f"
                : packed_arguments = ""
                : value = ""
                : value_provided = false

6) -fBar        = short option, key=f, value=Bar
                : prefix = "-"
                : raw_key = "f"
                : packed_arguments = ""
                : value = "Bar"
                : value_provided = true

7) -fbar        = 4 short options with keys: 'f', 'b', 'a', and 'r'
                : prefix = "-"
                : raw_key = "f"
                : packed_arguments = {"-b","-a","-r"}
                : value = ""
                : value_provided = false

8) -fbar        = long flag, key=bar, value=true
                : prefix = "-"
                : raw_key = "bar"
                : packed_arguments = ""
                : value = "true"
                : value_provided = true

8) -fno-bar     = long flag, key=bar, value=false
                : prefix = "-"
                : raw_key = "bar"
                : packed_arguments = ""
                : value = "false"
                : value_provided = true

9) -Wl,<args>   = long flag, key=Wl, value=<args>
                : prefix = "-"
                : raw_key = "Wl"
                : packed_arguments = ""
                : value = "<args>"
                : value_provided = true
```




## `basic_option_description`

This structure is the fundamental description of how an option or operand should be parsed by `parse_arguments`. A sequence of `option_description` structures are provided to `parse_arguments` and each one is evaluated in-order until a suitable `option_description` is found that can handle the input string. The presence or absence of appropriately set fields determines how the argument string is parsed. A default constructed `option_description` or one with no fields set is ignored by `parse_arguments` completely.

The `basic_option_description` type is defined as follows:

```C++
template<typename CharT>
struct basic_option_description {
  typedef CharT                     char_type;
  typedef std::basic_string<CharT>  string_type;
  typedef basic_variable_map<CharT> variable_map_type;
  typedef basic_option_pack<CharT>  option_pack;

  std::function<option_pack(const string_type &option)> unpack_option;

  std::function<std::pair<bool,string_type>(
    const string_type &raw_key, std::size_t posn, std::size_t argn,
    const variable_map_type &vm)> mapped_key;

  std::function<string_type(void)> key_description;

  std::function<string_type(void)> extended_description;

  std::function<
    any(const string_type &mapped_key, std::size_t posn, std::size_t argn,
      const string_type &value, const variable_map_type &vm)> make_value;

  std::function<string_type(void)> value_description;

  std::function<any(const string_type &key, const variable_map_type &vm)>
    make_implicit_value;

  std::function<string_type(void)> implicit_value_description;

  std::function<void(const variable_map_type &vm)> finalize;
};

typedef basic_option_description<char> option_description;
typedef basic_option_description<wchar_t> woption_description;
typedef basic_option_description<char16_t> option_description16;
typedef basic_option_description<char32_t> option_description32;

template<typename CharT>
using basic_options_group = std::vector<basic_option_description<CharT> >;

typedef std::vector<basic_option_description<char> > options_group;
typedef std::vector<basic_option_description<wchar_t> > woptions_group;
typedef std::vector<basic_option_description<char16_t> > options_group16;
typedef std::vector<basic_option_description<char32_t> > options_group32;

```

The elements represent the following.

### `unpack_option`


Unpack the raw option pack and return an object of `basic_option_pack`.
If `unpack_option` is not provided, then this description is assumed to
describe an operand argument.

Signature:

```C++
option_pack unpack_fn(const string_type &option);
```

The `option` argument is raw argument string received by `parse_arguments`.


If the option cannot be unpacked by this description, then return false
in the `did_unpack` field (or an empty option_pack). See
[`basic_option_pack`](#basic_option_pack) for information on the return
type.

This function is intended to essentially parse the option into its
constitute properties. Its important to understand that the function set
in this field should unpack or determine if the argument has a valid
syntax for this option, not validate its semantic value. That is to say,
this function should not determine if the _value_ of the option is
valid. For example whether `--foo` is a valid option for this
application, but rather whether or not `--foo` is a valid option syntax
and can be decomposed into an option, packed options, and a value if so
specified. The reason for an intermediate return value here is a
byproduct of the many different ways that an option argument can be
packed together. Having a single function that unpacks an option without
actually determining if the option has a valid value for the current
application removes the complexities of determining syntax validity from
the code that determines its value validity.

Beyond determining the validity of the option syntax, this function can also be used to inject hidden options that can be useful. For example, if `--foo` is given implies `--bar`, even if `--bar` was not provided, then the unpacked
option for `foo` can return `bar` in the `packed_arguments` field.

A note on operand values... If the options group _only_ contains
operands--or descriptions that do not have the `unpack_option`
set--then every argument is considered an operand---even if looks
like an option. For example, if there are no `option_descriptions`
with `unpack_option` set, then `--foo`, which looks like a option
flag, is considered a operand. This may not be what was intended.
Reasonable machinery in this case is to include a 'dummy' option
that has `unpack_option` set and where `mapped_key` throws an `unknown_option_error` indicating the unknown option. The EZ Interface includes such an 'dummy' [option](Defining-EZ-Interface-Operands#Dummy-Options).


### `mapped_key`

If this description can handle the given argument, return true and the
key that will be used in the variable map to represent this option or
operand depending on the presence or absence of `unpack_option`. That
is, this `option_description` should process the _semantic value_ of the
given raw key. If it does not, then return `false` as the first value.
For example, suppose this option description handles `--foo` options and
the string `--foo` was parsed. The `unpack_GNU` unpack function would
return `foo` as the raw string. If you would like to access this option
in the `variable_map` using the key `my_foo_key`, return
`{true,"my_foo_key"}`. Likewise, if the string `--bar` was parsed and
this `option_description` only handles `--foo` options, then return
`{false,{}}`.

Signature:

```C++
std::pair<bool,string_type>
mapped_key_fn(const string_type &raw_key, std::size_t posn, std::size_t argn,
const variable_map_type &vm);
```

- The `raw_key` argument is the `option_pack.raw_key` string returned by [`unpack_option`](#unpack_option).

- The `posn` argument is the nth option or operand parsed so far by `parse_arguments`.

- The `argn` argument is the nth argument parsed so far by `parse_arguments`.

- The `vm` argument is the current state of the `variable_map` based on the previous n-1 arguments parsed so far by `parse_arguments`.

- The return value is a pair where `first` indicates whether or not this `option_description` can accept this argument. The `second` field is a string representing the key to be used in the `variable_map`.


If `unpack_option` is set and can successfully unpack the argument, then the argument is an option otherwise the argument is considered an operand. See [`unpack_option`](#unpack_option).

Regardless of whether or not the argument is an option or an
operand, the implementation of `mapped_key_fn` can selectively choose
to handle or not to handle the argument. For example, if this `option_description` represents the `--foo` option, it should return `true` if the argument's `raw_key` equals `foo` and return false for everything else. It can additionally discriminate based on the option's or operand's position in the argument list. A common use case is for some utility:

```sh
> foo infile outfile
```

Where `infile` is always first and `outfile` is always second.


### `key_description`

Return the human-readable description for this option. The value is not used for options parsing but intended to be used with [help formatting](EZ-Interface-Help-Formatting).

Signature:

```C++
string_type key_description_fn(void)
```

* The return value is an appropriately formatted string

This does not necessarily need to be the result provided in `mapped_key` but can be any meaningful string based on the need. For example, suppose for some
nonstandard syntax the key `--foo1bar --foo2bar` is possible, a
reasonable response from this function could be: `foo[integer]bar`. Another example is in the case of long and short options. Typically
the short option is hidden and the long option is fully specified
with a description containing the associated short option. That is:
`--foo, -f`.

In the [EZ Interface](EZ-Interface), the [default formatter](EZ-Interface-Help-Formatting.md#default-formatter) considers the description hidden if the `key_description` field is not set. Likewise, [`set_default_option_spec`](Customizing-EZ-Interface-Behavior.md#setting-the-default-option-spec) sets a function that returns a string with identifiers that participate in substitution of values handled by the [default formatter](EZ-Interface-Help-Formatting.md#default-formatter) namely `%?V{ <%V%?I{=%I}{}>}{}`.


### `extended_description`

Return the human-readable extended description for this option. The
value is not used for options parsing but intended to be used with [help
formatting](EZ-Interface-Help-Formatting).

Signature:

```C++
string_type extended_description_fn(void)
```

* The return value is an appropriately formatted string

This can be any meaningful string based on the need.

In the [EZ Interface](EZ-Interface), the [default
formatter](EZ-Interface-Help-Formatting.md#default-formatter) provides
simple substitution and wrapping of this result string.


### `make_value`

If set return the semantic value of the argument as an `any` object as
determined by the contents of the other parameter.

If the description represents an option, then the parser requires an
argument string either through a [packed option string](#basic_option_pack)
or through an argument to be parsed next. If not set, the parser interprets the
option as explicitly forbiding option values. I.e. `--foo=bar` or `--foo bar`
will return an error unless the `bar` is a valid operand in the later case.

If set and the description is an operand, then convert the operand to a semantic value. If not set, then the parser will store a default-constructed `any` object in the `variable_map`.

Signature

```C++
any make_value_fn(const string_type &mapped_key, std::size_t posn,
  std::size_t argn, const string_type &value, const variable_map_type &vm);
```

- The `mapped_key` argument is the value returned by
[`option_pack.mapped_key`](#mapped_key_fn). This can be useful for
checking the state of the `variable_map` and throwing an errors or if
the semantic value depends on the current state of the `variable_map`.

- The `posn` argument is the nth option or operand parsed so far by `parse_arguments`.

- The `argn` argument is the nth argument parsed so far by `parse_arguments`.

- The `value` argument is the raw argument string provided either by the packed value or the subsequent parsed argument. This function should interpret this value and return the semantic meaning in an `any` object. N.B., it is possible this string may be empty as it is possible to explicitly provide an empty string argument.

- The `vm` argument is the current state of the `variable_map` based on the previous n-1 arguments parsed so far by `parse_arguments`.

- The return value is an `any` object representing the interpreted value of `value` to be stored in the `variable_map` under the key `mapped_key`.

If conversion of the `value` string to an `any` obejct fails, thow the appropriate exception indicating the failure. It an application-specific exception is desired, it is suggested that `invalid_argument_error` be thrown with a nested application-specific exception but it is not required. ie

```C++
any my_make_value_fn(const string_type &mapped_key, std::size_t posn,
  std::size_t argn, const string_type &value, const variable_map_type &vm)
{
  try {
    // try to convert val

    return any(result);
  }
  catch (...) {
    std::throw_with_nested(invalid_argument_error{posn,argn});
  }
}
```

Likewise, although there are no restrictions on what the `make_value` function performs, it is recommended that exceptions should
only be thrown for cases where the option is valid but the value of
the option is not. That is, it shouldn't be used to handle mutual
exclusivity or other cases where the option itself is improper. A
good example of where to throw an exception would be an option
`--foo` with a numeric argument. For example `--foo 5`. Suppose that
you would also like to support the ability to spell out the number:
`--foo five`. The `make_value` function needs to parse the string
`five` and return the integer `5` in a `any` object. If the given string
doesn't correspond to a number, for example `--foo bar` as `bar` is not a
number, then it is reasonable for `make_value` to throw an
`co::invalid_argument_error` exception.


### `value_description`

Return the human-readable description for this option's value. The value
is not used for options parsing but intended to be used with [help
formatting](EZ-Interface-Help-Formatting). For example, suppose the
option `--foo` expects an integer argument type. A reasonable return
value could be `integer`.

Signature:

```C++
string_type value_description_fn(void)
```

* The return value is an appropriately formatted string

This can be any meaningful string based on the need.

In the [EZ Interface](EZ-Interface), the [default
formatter](EZ-Interface-Help-Formatting.md#default-formatter) provides
simple substitution and wrapping of this result string.


### `make_implicit_value`

If set return the implicit semantic value as an `any` object for the
given `mapped_key` to be stored in the given `variable_map`. When
parsing, setting the `make_implicit_value` field indicates that an
option-argument is optional. If it is not set, the an option argument is
explicitly forbidden.

For example suppose the `--foo` option accepts optional arguments. If
`--foo arg` was given, the `arg` argument is converted to its semantic
value using [`make_value`](#make_value). If an argument was not
provided, then `make_implicit_value` is called and the result is stored
in the `variable_map`. Likewise, if the `--bar` option does not permit
arguments, do not set `make_implicit_value`.

Signature:

```C++
  any make_implicit_value(const string_type &mapped_key,
    const variable_map_type &vm);
```

- The `mapped_key` argument is the value returned by
[`option_pack.mapped_key`](#mapped_key_fn). This can be useful for
checking the state of the `variable_map` and throwing an errors or if
the semantic value depends on the current state of the `variable_map`.

- The `vm` argument is the current state of the `variable_map` based on
the previous n-1 arguments parsed so far by `parse_arguments`.

- The return value is an `any` object representing the desired implicit
valueto be stored in the `variable_map` under the key `mapped_key`.


### `implicit_value_description`

Return the human-readable description for this option's implicit value.
The value is not used for options parsing but intended to be used with
[help formatting](EZ-Interface-Help-Formatting). For example, suppose
the option `--foo` has a default value of `5`. A reasonable return value
could be `5`.

Signature:

```C++
string_type value_description_fn(void)
```

* The return value is an appropriately formatted string

This can be any meaningful string based on the need.

In the [EZ Interface](EZ-Interface), the [default
formatter](EZ-Interface-Help-Formatting.md#default-formatter) provides
simple substitution and wrapping of this result string.



###  `finalize`

If set, this function is called for each option_description by the
[`parse_arguments`](Parsing-Arguments) function after all options are
parsed. This function is ignored by
[`parse_incremental_arguments`](Parsing-Arguments). A typical use of
this function is to inspect the state of the `variable_map` argument for
option-specific inconsistencies or illegal combinations. For example, if
a minimum number of options are expected, the variable_map_type can be
queried to see if it has been satisfied and throw an error if not. There
is no restriction on what this function can or cannot do.

Signature:

```C++
  void finalize_fn(const variable_map_type &vm);
```

