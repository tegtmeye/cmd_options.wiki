First and foremost, the EZ Interface is a simple wrapper around the [Advanced Interface](Advanced-Interface) so any feature that you like or dislike can be modified as necessary to achieve your goals. The interface is broken down into several parts:

1. **_Option and operand creation:_** Each of the supported types of options and operands are created via a free function with reasonable defaults.

1. **_POSIX and GNU extended option handling:_** Each given option string can be parsed according to the full POSIX or GNU extended option syntax guidelines. That is, using the EZ Interface for option or operand creation will guarantee option syntax compliance according to these guidelines. There is no way to change this behavior within the EZ Interface but it is fairly trivial to inject your own syntax handling code using the Advanced Interface.

1. **_Option and operand formatting:_** Using the EZ Interface automatically outputs fully formatted help-style strings for all options built on fundamental types. If using your own type, simply overload `operator<<(std::stream &out, your_type)` to gain support. If can't or don't want to overload `operator<<`, another mechanism exists. Formatting provides basic, but not full, unicode support as well. See [Unicode Support](Unicode-Support) for more information.

All code lives in the namespace `cmd_options`. Here it is abbreviated to `co`. That is: 

```C++
namespace co = cmd_options;
```

The general sequence of events are:

1. Specify one or more option and operands in `co::option_description` objects and place them into a `std::vector<co::options_group>` (typedef'ed as a `co::options_group`. See [Creating Options and Operands](#creating-options-and-operands).
1. Provide the `co::options_group` and the given arguments to be parsed to the parse function `co::parse_arguments`. The return value is a `std::multimap<std::string,co::any>` (typedef'ed as `co::variable_map`).
2. Query the `co::variable_map` to determine what was parsed. The keys of the `co::variable_map` are the option names or the provided key string for operands. The mapped values are `co::any` objects (which is typedef'ed to `boost::any` or `std::any` depending if you are compiling with C++17) holding the value of the option or operand or a default-constructed `co::any` if the argument was optional.

## Creating Options and Operands

An option or operand description is simply an properly-outfitted `option_description` structure. You can create a default `option_description` and use it to parse command arguments but it will not do anything. That is, it will not participate in the parsing. You can create any number of options or operands but there are no checks to ensure they do not conflict. Option descriptions are evaluated in-order before operand descriptions so make sure that one does not override or hide another unless that is what you want. For example:

```C++
co::option_description desc1 = ... // assume looks for --foo integer_arg
co::option_description desc2 = ... // assume looks for --foo string_arg
```

If `desc1` appears before `desc2` in the options group given to the parse function, argument conversion to an integer will _always_ be attempted, possibly throwing an error if the conversion fails.

The EZ Interface uses free-functions to create an `option_description` with the required functionality based on the function's arguments. Each option can also be _hidden_. That is, it will fully participate in the parsing of the arguments but it will not be visible in any formatted output. Operands are always hidden in formatted output. See the [[FAQ | FAQ#why-doesnt-operands-participate-in-formatted-output ]] for why this is the case.

### Options

Making an option has one of two general forms:

* `make_option(opt_spec,[value],ext_desc,[constraints],[delim]);`
* `make_hidden_option(opt_spec,[value],[constraints],[delim]);`

Where:

* **opt_spec** is a character string of the form: `long_opt,short_opt`. Meaning, accept `--long_opt` or `-short_opt`. The `long_opt` specifier can be a character sequence of any length or value other than the _delimiter_ which by default is the ASCII comma. The `short_opt` must be a single character. Either may be omitted but at least one must be present. If the option was given during parsing, the `long_opt` without the `--` prefix is the key in the returned `co::variable_map` if both a long or short option is specified. If only a short option was specified, then the `short_opt` is the key in the `co::variable_map`.

   For example, the following accepts either `--foo` or `-f`.

   ```C++
   co::option_description desc = co::make_option("foo,f",...);
   ```

   After parsing, the key is the long option. For example:

   ```C++
   // given '--foo ...'
   co::variable_map vm = co::parse_arguments(...desc...);

   std::size_t n_foo = vm.count("foo"); // returns 1
   ```

* **value** If given, it is an instance of type `co::value<T>` where `T` is the type that the argument string should be converted to. Support for all fundamental types is included including strings. After converting the string into the given type, it is stored as the `mapped_type` in the resulting `co::variable_map` embedded in an instance of `co::any`. The `co::value` interface is:

   ```C++
   template<typename T>
   struct value {
     typedef T value_type;

     value<T> & implicit(const T &val);
   };
   ```

   If `value` is missing then the option strictly does not accept an argument. In this case, the mapped value in the resulting `co::variable_map` is a default-constructed `co::any`. If `value` is provided, then an argument is optional if an implicit value is set, otherwise the argument is required. If an argument is optional and not provided, the value stored in the mapped `co::any` is the specified implicit value.

   For example:

   ```C++
   co::option_description desc1 = co::make_option("foo,f",...); // no co::value
   co::option_description desc2 = co::make_option("bar,b",co::value<int>()); // arg required
   co::option_description desc3 = co::make_option("baz,z",co::value<int>().implicit(42)); // arg optional
   ```

   The option `--foo` or `-f` strictly does not take a argument, `--bar` or `-b` _requires_ an argument, and `--baz` or `-z` may or may not take an argument. That is:

   ```C++
   co::variable_map vm;

   // given '--foo ...'
   vm = co::parse_arguments(...desc1...); // OK

   // given '--foo arg ...'
   vm = co::parse_arguments(...desc1...); // throws error

   // given '--bar ...'
   vm = co::parse_arguments(...desc2...); // throws error

   // given '--bar arg ...'
   vm = co::parse_arguments(...desc2...); // OK

   // given '--baz ...'
   vm = co::parse_arguments(...desc3...); // OK value is 42

   // given '--baz 99 ...'
   vm = co::parse_arguments(...desc3...); // OK value is 99
   ```

* **ext_desc** If not a hidden option, then `ext_desc` is simply a string containing a human-readable description of what the option does. This string is only used during formatted conversion to a help string. See [Unicode Support](Unicode-Support) for how to use this string with local dialects.

* **constraints** If provided, an instance of `co::constrain` that evaluates the resulting `co::variable_map` for number of occurrences, argument position, and mutual inclusion/exclusion throwing an error if violated. `co::constrain` has the summary:

   ```C++
   struct constrain {
     constraint & occurrences(std::size_t n);
     constraint & occurrences(std::size_t n, std::size_t m);
     constraint & mutually_exclusive(const std::vector<std::string> &mapped_key_vec);
     constraint & mutually_inclusive(const std::vector<std::string> &mapped_key_vec);
     constraint & at_position(int n);
     constraint & at_argument(int n);
   };
   ```

   Setting `occurrences(n)` or `occurrences(n,m)` causes an error to be thrown if exactly `n` or between `n` and `m` occurrences of the option are seen. For example:

   ```C++
   co::option_description desc1 = co::make_option("foo,f",
     co::constrain().occurrences(2)); // exactly 2 occurrences of --foo
   co::option_description desc2 = co::make_option("foo,f",
     co::constrain().occurrences(3,4)); // exactly 3 or 4 occurrences of --foo
   ```

   Setting `mutually_exclusive` or `mutually_inclusive` to a list of the `co::variable_map` keys causes an error if those keys are present or not-present with this option in the `co::variable_map`. For example:

   ```C++
   co::option_description desc1 = co::make_option("foo,f",
     co::constrain().mutually_exclusive({"bar"})); // error if --foo is given with --bar
   co::option_description desc2 = co::make_option("foo,f",
     co::constrain().mutually_inclusive({"baz"})); // error if --foo is NOT given with --baz
   ```

   Setting `at_position` specifies where the options is allowed to be specified in the option sequence. This behavior is not very typical. Position in this context is a counter that starts at zero and increases by one for every occurrence of _any_ option. For example:

   ```C++
   co::option_description desc = co::make_option("foo,f",
     co::constrain().at_position(3)); 

   co::variable_map vm;

   // given '--foo ...'
   vm = co::parse_arguments(...desc...); // error

   // given '--foo --bar --baz...'
   vm = co::parse_arguments(...desc...); // error

   // given '--baz --bar --foo...'
   vm = co::parse_arguments(...desc...); // OK
   ```

   Setting `at_argument` specifies where the options is allowed to be specified in the argument sequence. This behavior is not very typical. Position in this context is a counter that starts at zero and increases by one for every occurrence of _either_ an option or an operand. For example:

   ```C++
   co::option_description desc = co::make_option("foo,f",
     co::constrain().at_argument(3)); 

   co::variable_map vm;

   // given '--foo ...'
   vm = co::parse_arguments(...desc...); // error

   // given '_operand_ --bar --baz...'
   vm = co::parse_arguments(...desc...); // OK

   // given '--baz _operand_ --foo...'
   vm = co::parse_arguments(...desc...); // OK
   ```

* **delim** If provided, it is a single character that is used instead of the ASCII comma when decomposing the `opt_spec`. This behavior is not very typical but is useful if a valid key contains the default comma character. For example:

   ```C++
   co::option_description desc = co::make_option("W,all|a",'|');

   co::variable_map vm;

   // given '--W,all ...' or '-a'
   vm = co::parse_arguments(...desc...); // OK
   ```