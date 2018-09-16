The Advance Interface is simply two structures that are configured according to the desired behavior. One is the returned value from an option unpack function and the other is the option (or operand) description itself. Depending on whether the field is set or not and what the field returns determines the parse behavior. Client applications can configure the fields as desired so long as the pre- and post-conditions are maintained.


### `basic_option_pack`

Structure describing an unpacked argument. Its important to understand that this structure is intended to represent an unpacked argument, not its semantic value. That is to say, the function that returns an object of this type should not determine if the _value_ of the option is value, for example whether `--foo` is a valid option for this application, but rather whether or not `--foo` is a valid syntax and can be decomposed into an option, packed options, and a value if so specified. The reason for an intermediate return value here is a byproduct of the many different ways that an option argument can be packed together and having a single function that unpacks an option without actually determining if the option has a valid value for the current application removes the complexities of determining syntax validity from the code that determines its value validity.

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
```

```C++
/*
  Structure describing an unpacked argument.

  bool did_unpack;
  bool value_provided;
  string_type prefix;
  string_type raw_key;
  std::vector<string_type> packed_arguments;
  string_type value;

  The elements represent:
    - \c did_unpack A boolean value indicating that the structure
    contains the result of unpacking the given argument into its
    constitute properties.

    - \c value_provided A boolean value indicating that the argument
      contained a packed value. This is necessary because it is possible
      to explicitly provide an empty value

    - \c prefix A string specifying the option prefix, ie '-' or '--'

    - \c raw_key A string containing the raw key.

    - \c packed_arguments A vector of strings containing any remaining
    packed arguments if present. If the arguments require a prefix, they
    must be prepended to each argument otherwise it will be considered an
    operand argument. For example, if you wish to allow "-abcd" to be
    equivalent to "-a -b --cat=dog -d", then the raw key is "a" and the
    packed options are: {"-b","--cat=dog","d"}. An appropriate unpack
    method could add packed arguments for other reasons. For example, if
    "-b" always implies a hidden (deprecated) "--bar_old", then raw_key
    is "b" and include "--bar_old" to the packed arguments;

    - \c value A string containing the value if present.



  This structure is intended to represent an unpacked argument, not it's
  semantic value and is a byproduct of the many different ways that an
  option argument can be packed together. For example: here are some
  known ways that option arguments can be represented:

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

      8) -nobar       = long flag, key=bar, value=false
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
*/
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




```C++
template<typename CharT>
struct basic_option_description {
  typedef CharT                     char_type;
  typedef std::basic_string<CharT>  string_type;
  typedef basic_variable_map<CharT> variable_map_type;
  typedef basic_option_pack<CharT>  option_pack;

  /*
    Unpack the raw option pack. If \c unpack_option is not provided,
    then this description is assumed to describe an operand argument.

    If the option cannot be unpacked by this description, then return
    false in the \c did_unpack field (or an empty option_pack).

    This function is intended to essentially parse the option
    into its constitute properties but it can also be used to inject
    hidden options that can be useful. For example, if --foo is given
    implies --bar, even if --bar was not provided, then the unpacked
    option for "foo" can return "bar" in the \c packed_arguments field.

    A note on operand values... If the options group _only_ contains
    operands--or descriptions that do not have the \c unpack_option
    set--then any argument is considered a operand---even if looks
    like an option. For example, if there are no option_descriptions
    with \c unpack_option set, then '--foo', which looks like a option
    flag, is considered a operand. This may not be what was intended.
    Reasonable machinery in this case is to include a 'dummy' option
    that has \c unpack_option set and where \c mapped_key throws a \c
    unknown_option_error indicating the unknown option.
  */
  std::function<option_pack(const string_type &option)> unpack_option;

  /*
    If this description can handle the given argument, return true
    and the key that will be used in the variable map to represent this
    option or operand depending on the presence or absence of
    \c unpack_option.

    If unpack_option is set and can successfully unpack the argument,
    then the argument is an option and \c mapped_key should return the
    mapped key for the given raw key (without any prefix) as provided by
    the \c option_pack.

    If unpack_option is not set, then the argument is an operand and
    mapped_key should return the appropriate mapped key for the default
    raw key \c default_operand_key (or simply return \c default_operand_key).

    If \c mapped_key is not set then this description will be marked to
    handle the argument and \c raw_key will be used for the key in the
    variable map. This means that this description will match all
    options is \c unpack_option is set (ie accept all unknown options
    able to be unpacked by \c unpack_option) and will match all operands
    if \c unpack_option is not set (ie accept an indefinite list of
    operands).

    Regardless of whether or not the argument is an option or an
    operand, the implementation of \c mapped_key can selectively choose
    to handle or not to handle the argument based on the option's or
    operand's position in the argument list. \c posn is the ith option
    or operand in the argument list and \c argn is the current argument
    number. A common use case is for some utility:

      foo infile outfile

    Where \c infile is always first and \outfile is always second.
  */
  std::function<std::pair<bool,string_type>(
    const string_type &raw_key, std::size_t posn, std::size_t argn,
    const variable_map_type &vm)> mapped_key;

  /*
    Return the human-readable description for this option. This does not
    necessarily need to be the result provided in \c mapped_key
    (although it often does). The value is not used for options parsing
    but typically used in the help message. For example, supposed this
    option is given by --foo, return "--foo". This value can be any
    meaningful string based on the need. For example, suppose for some
    nonstandard syntax the key --foo1bar --foo2bar is possible, a
    reasonable response from this function could be: "foo[integer]bar".
    Another example is in the case of long and short options. Typically
    the short option is hidden and the long option is fully specified
    with a description containing the associated short option. That is:
    --foo, -f.

    If \c key_description is not set, then the option is considered to
    be hidden.
  */
  std::function<string_type(void)> key_description;

  /*
    Return a human-readable concise description of this option's
    functionality.
  */
  std::function<string_type(void)> extended_description;

  /*
    Operand option case:
      -- interpret the option value (make_value is set)
      -- use default constructed value (make_value is not set)

    If set, return the value of the argument as a any as
    determined by the contents of the second parameter. If not set, the
    option explicitly forbids option values. I.e. --foo=bar or --foo bar
    will return an error unless the 'bar' is a valid operand in the
    later case.

    The function's first parameter is the string given as the option's
    mapped_key exactly as provided by the \c map_long_key and/or \c
    map_short_key function. This can be useful for checking the state of
    the vm and throwing an error if too many instances of a certain
    option has been given or if certain combinations of options are
    mutually-exclusive or inclusive.

    If the argument was an operand, then the first parameter is the
    result of \c implicit_key if set or a default-constructed
    string_type if not set.

    The function's second parameter is the string given as the options
    value. It is possible for this value to be empty in the case where
    the given option is explicitly set to be empty. For example, the
    value of --foo "" is explicitly given (not missing) to be the empty
    string. The \c make_value function must be prepared to handle this
    case. This does not happen in the case of compound arguments. For
    example, the values in  -f"" and --foo="" are considered missing.

    The provided variable map may be used to selectively set the value
    based on the current state of the argument parsing or examine the
    current contents of the map to ensure validity before returning the
    value. For example, if only a certain number of options with the
    same key are valid or if certain combinations of options are
    mutually-exclusive.

    Throw an appropriate exception for invalid values
    (co::invalid_argument_error with the appropriate nested exception is
    preferred). It is important to understand that exceptions should
    only be thrown for cases where the option is valid but the value of
    the option is not. That is, it shouldn't be used to handle mutual
    exclusivity or other cases where the option itself is improper. A
    good example of where to throw an exception would be an option
    '--foo' with a numeric argument. For example '--foo 5'. Suppose that
    you would also like to support the ability to spell out the number:
    '--foo five'. The 'make_value' function needs to parse the string
    'five' and return the integer '5' in a co::any. If the given string
    doesn't correspond to a number, '--foo bar' that is, 'bar' is not a
    number, then it is reasonable for make_value to throw an
    'co::invalid_argument_error' exception.
  */

  std::function<
    any(const string_type &mapped_key, std::size_t posn, std::size_t argn,
      const string_type &value, const variable_map_type &vm)> make_value;

  /*
    Return the human-readable description for this option's value. This
    description is not used for parsing but rather automatic help
    messages. For example, suppose the option --foo expects an integer
    argument type. A reasonable return value would be 'integer'.
  */
  std::function<string_type(void)> value_description;

  /*
    Non-operand option cases:
      -- strictly do not provide a value (no make_value)
        -- option has an implicit, possibly empty, value (uses
          make_implicit_value)
        -- no implicit value, use default constructed

      -- provided value is optional (make_value exists)
        -- if given, option uses provided value (calls make_value)
        -- if missing, use an implicit, possibly empty, value
            (uses make_implicit_value)
        -- no implicit value, use default constructed

      -- providing a value is mandatory (make_value exists, no
         make_implicit_value)
        -- use the one provided (calls make_value)

    If set, return the implicit value of the option as a any
    object. This value is used whenever the option either explicitly
    forbids a value or it is optional and one is not provided. If not
    set, the value defaults to \c string_type().

    The function's first parameter is the string given as the option's
    key exactly as provided to the option without the long- or
    short_option_flag prefix. This is useful to deal with nonstandard
    syntaxes. For example, given -frtti vs -fno-rtti, the
    variable_map_type key could be 'rtti' with a boolean value. The
    option forbids values so the mapped value must be determined by the
    key (specifically the presence or absence of the 'no' prefix.
  */
  std::function<any(const string_type &key, const variable_map_type &vm)>
    make_implicit_value;

  /*
    Return the human-readable description for this option's implicit
    value. This description is not used for parsing but rather automatic
    help messages. For example, suppose the option --foo has an implicit
    value of '5' if another value was not provided. A reasonable return
    value from this function would be "5".
  */
  std::function<string_type(void)> implicit_value_description;

  /*
    If set, this function is called for each option_description by the
    parse_* functions after all options are parsed. A typical use of
    this function is to inspect the state of the variable_map_type
    argument for option-specific inconsistencies or illegal
    combinations. For example, if a minimum number of options are
    expected, the variable_map_type can be queried to see if it has been
    satisfied and throw an error if not.
  */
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