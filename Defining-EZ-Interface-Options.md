Option creation using the EZ Interface uses a free function inspired by Boost's `program options` library. It has the following general form:

`make_option(opt_spec,[value],[ext_desc],[constraints],[delim]);`

## opt_spec

A character string of the form: `long_opt,short_opt,mapped_key`. Meaning, accept `--long_opt` or `-short_opt` and access it in the resulting `co::variable_map` by `mapped_key`. The `long_opt` specifier can be a sequence of any length while the `short_opt` must be a single character. The value must be be from POSIX's [portable character set](https://en.wikipedia.org/wiki/Portable_character_set) other than the _delimiter_ which by default is the ASCII comma. Either the `long_opt` or the `short_opt` may be omitted but at least one must be present. The value of `mapped_key` can be any valid character string within the current character encoding including the value of `mapped_key` given in some other `make_operand` or `make_option`. If `mapped_key` was provided, it is the key to which the option may be accessed in the resulting `co::variable_map`. If `mapped_key` was omitted, then the key is the `long_opt` without the `--` prefix if it was given. Otherwise it is the `short_opt`.

   For example, the following accepts either `--foo` or `-f`.

   ```C++
   co::options_group grp{
     co::make_option("foo,f,foo-key",...)
   }
   ```

   After parsing, the key is `foo-key`. For example:

   ```C++
   // given '--foo ...'
   co::variable_map vm = co::parse_arguments(grp,...);

   std::size_t n_foo = vm.count("foo-key"); // returns 1
   ```

## value

If given, it is an instance of type `co::value<T>` where `T` is the type that the argument string should be converted to. All fundamental types including strings are supported. After converting the argument string into the given type, it is stored as the `mapped_type` in the resulting `co::variable_map` embedded in an instance of `co::any`. The `co::value` interface is:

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

   If `value` is missing then the option strictly does not accept an argument. In this case, the mapped value in the resulting `co::variable_map` is a default-constructed `co::any`. If `value` is provided, then an argument is optional if an implicit value is set, otherwise the argument is required. If an argument is optional and not provided, the value stored in the mapped `co::any` is the specified implicit value.

   For example:

   ```C++
   co::options_group grp1{
     co::make_option("foo,f",...) // strictly no argument
   }
   co::options_group grp1{
     co::make_option("bar,b",co::value<int>()) // strictly require an argument
   }
   co::options_group grp1{
     co::make_option("baz,z",co::value<int>().implicit(42)) // argument optional
   }
   ```

   The option `--foo` or `-f` strictly does not take a argument, `--bar` or `-b` _requires_ an argument, and `--baz` or `-z` may or may not take an argument. That is:

   ```C++
   co::variable_map vm;

   // given '--foo ...'
   vm = co::parse_arguments(grp1,...); // OK

   // given '--foo arg ...'
   vm = co::parse_arguments(grp1,...); // throws error

   // given '--bar ...'
   vm = co::parse_arguments(grp2,...); // throws error

   // given '--bar arg ...'
   vm = co::parse_arguments(grp2,...); // OK

   // given '--baz ...'
   vm = co::parse_arguments(grp2,...); // OK value is 42

   // given '--baz=99 ...'
   vm = co::parse_arguments(grp2,...); // OK value is 99
   ```

   **Note**

   POSIX explicitly prohibits options with optional arguments:

   ```
   12.2 Utility Syntax Guidelines

   Guideline 7:
   Option-arguments should not be optional.
   ```

   This behavior is a GNU extension but as of this writing, the behavior is poorly documented in GNU's option syntax manuals. In **cmd_options**, the behavior follows GNU, which Boost's **program_options** also follows. Specialized behavior is needed due to the ambiguity that is created with optional arguments. For example, suppose the utility `foo` takes a single option with a optional argument `--opt or -o`. This utility also takes an operand. Now consider the command line invocation:

   ```bash
   > foo --opt bar
   ```

   In this case, is `bar` the optional argument to `--opt` or is it an operand?

   GNU chooses to handle this ambiguity by requiring that a *packed* option be used as the only way to supply an argument to such an option. For example:

   ```bash
   > foo --opt bar # --opt has no arg, bar is an operand
   > foo --opt=arg bar # --opt's argument is 'arg', bar is an operand
   > foo -o bar # -o has no arg, bar is an operand
   > foo -oarg bar # -o's argument is 'arg', bar is an operand
   ```

   The `description` field is only used during formatted output and defaults to `arg`. This value can be optionally set to a more meaningful value if desired. For example, suppose the option `--opt` expects an integer, a reasonable value to set the description would be `integer`.

   ```bash
   > foo --help
     --opt <integer>        The opt option expects an integer argument
   ```

## ext_desc

If given, then `ext_desc` is simply a string containing a human-readable description of what the option does. This string is only used during formatted conversion to a help string. The [default formatter](EZ-Interface-Help-Formatting#default-formatter) includes a simple substitution engine that will replace certain sequences with the human-readable descriptions of various option aspects. These are:

   1. '%V' - Replace with the 'value' description as above.
   1. '%I' - Replace with the implicit value description as above
   1. '%K' - Replace with the full option description (generally not recommended).

For example, given the utility foo with option:

   ```C++
     co::options_group grp1{
       ...
       co::make_option("bar,b",
         co::value<int>().description("integer").implicit(42), // argument optional
         "This option takes an optional %V argument with a default value "
         "of %I if not provided"),
       ...
     }
   ```

Results in:

   ```
   > foo --help
     --bar,-b <integer=42>        This option takes an optional integer argument
                                  with a default value of 42 if not provided
   ```

The substitution engine also supports simple conditionals. The `%?` along with the replacement key above followed by a _true clause_ and a _false clause_ surrounded by brackets can be used to create complicated description text. To include one of `%`, `{`, `}`, or `\` simply escape it with a `\`. For example `\%\{\}\\` results in `%{}\`. The substitution syntax can also be nested arbitrarily deep. For example:

   ```C++
     co::options_group grp1{
       ...
       co::make_option("bar,b",
         co::value<int>().description("percent").implicit(42), // argument optional
         "This option takes an optional %V argument with a "
         "%?I{default value of %I\%}{unspecified value} if not provided}"),
       ...
     }
   ```

Results in:

   ```
   > foo --help
     --bar,-b <percent=42>        This option takes an optional percent argument
                                  with a default value of 42% if not provided
   ```

The above example is nonsensical because the desired text could have just been entered directly knowing that the implicit value was specified. The advantage of providing substitution keys is when dealing with internationalization where the text of each description may be localized.

See [Unicode Support](Unicode-Support) for how to use this string with local dialects.

## constraints

If provided, an instance of `co::constrain` that evaluates the resulting `co::variable_map` for number of occurrences, argument position, and mutual inclusion/exclusion throwing an error if violated. `co::constrain` has the summary:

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


       bool will_preempt(void) const;
       /*
         Cease parsing after processing. This overrides `occurrences`
       */
       basic_constraint<CharT> & preempt(bool value = true);

 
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

   Setting `occurrences(n)` or `occurrences(n,m)` causes an error to be thrown unless exactly `n` or between `n` and `m` occurrences of the option are seen. For example:

   ```C++
   co::option_description desc1 = co::make_option("foo,f",
     co::constrain().occurrences(2)); // exactly 2 occurrences of --foo
   co::option_description desc2 = co::make_option("foo,f",
     co::constrain().occurrences(3,4)); // exactly 3 or 4 occurrences of --foo
   ```

   If `preempt` is set, this option or operand will be processed like usual but parsing will then cease. This is specifically useful for cases like `--help` or `--version`. For example, suppose you have command line syntax like:

   ```bash
   my_utility [OPTIONS] operand1 operand2
   ```

  And you wish to add the option `--help` that will display a help message and then exit. If `preempt` was not set for the `--help` option, `operand1` and `operand2` would be required to be given also otherwise the parsing would be invalid. That is to say, setting `preempt` for the `--help` option means given:

   ```bash
   my_utility --help operand1 operand2
   ```
  
   argument processing stops after the parser sees `--help` and `operand1` and `operand2` are ignored.


   Setting `mutually_exclusive` or `mutually_inclusive` to a list of the `co::variable_map` keys causes an error if those keys are present or not-present with this option in the `co::variable_map` but only if the options was evaluated. For example:

   ```C++
   co::option_description desc1 = co::make_option("foo,f",
     co::constrain().mutually_exclusive({"bar"})); // error if --foo is given with --bar
   co::option_description desc2 = co::make_option("foo,f",
     co::constrain().mutually_inclusive({"baz"})); // error if --foo is NOT given with --baz
   ```

   Setting `at_position` specifies where the options is allowed to be specified in the option sequence. This behavior is not very typical. Position in this context is a counter that starts at zero and increases by one for every occurrence of _any_ option. For example:

   ```C++
   co::options_group grp{
     co::make_option("foo,f",co::constrain().at_position(3))
   };

   co::variable_map vm;

   // given '--foo ...'
   vm = co::parse_arguments(grp,...); // error

   // given '--foo --bar --baz...'
   vm = co::parse_arguments(grp,...); // error

   // given '--baz --bar --foo...'
   vm = co::parse_arguments(grp,...); // OK
   ```

   Setting `at_argument` specifies where the options is allowed to be specified in the argument sequence. This behavior is not very typical. Position in this context is a counter that starts at zero and increases by one for every occurrence of _either_ an option or an operand. For example:

   ```C++
   co::options_group grp{
     co::make_option("foo,f",co::constrain().at_argument(3))
   };

   co::variable_map vm;

   // given '--foo ...'
   vm = co::parse_arguments(grp,...); // error

   // given '_operand_ --bar --baz...'
   vm = co::parse_arguments(grp,...); // OK

   // given '--baz _operand_ --foo...'
   vm = co::parse_arguments(grp,...); // OK
   ```

## delim

If provided, it is a single character that is used instead of the ASCII comma when decomposing the `opt_spec`. This behavior is not very typical but is useful if a valid key contains the default comma character. For example:

   ```C++
   co::option_description desc = co::make_option("W,all|a",'|');

   co::variable_map vm;

   // given '--W,all ...' or '-a'
   vm = co::parse_arguments(...desc...); // OK
   ```

## Dummy Options

If the options group given to `parse_arguments` _only_ contains operands, then every argument is considered an operand---even if looks like an option. For example, if there are no `option_descriptions` with `unpack_option` set, then `--foo`, which looks like a option flag, is considered a operand. Although this behavior is technically correct, this may not be desired as the resulting error can be confusing to the user. The EZ Interface includes a 'dummy option' designed to simply pose as an option and always fail to unpack the argument. If this dummy argument is included in the `options_group` as the last element, then arguments that look like operands will result in an `unknown_option_error` rather than failed operand.

```C++
template<typename CharT>
inline basic_option_description<CharT> make_options_error(void);
```

For example:

```C++
vo::options_group grp{
  co::make_operand("my_key1",value<std::string>())
};

// given '--foo' results in the 'my_key1' operand
// having the value '--foo'
vm = co::parse_arguments(grp,...);
```

Whereas

```C++
vo::options_group grp{
  co::make_operand("my_key1",value<std::string>()),
  co::make_options_error()
};

// given '--foo' results in unknown_option_error
vm = co::parse_arguments(grp,...);
```

[Previous: EZ Interface](EZ-Interface) | [Next: Defining Operands](Defining-EZ-Interface-Operands)