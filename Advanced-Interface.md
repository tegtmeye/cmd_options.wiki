The Advance Interface is simply an `options_description` type with exposed function object fields. Depending on whether the field is set or not and what the field returns determines the parse behavior. Client applications can configure the field functions as desired so long as the pre- and post-conditions are maintained.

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