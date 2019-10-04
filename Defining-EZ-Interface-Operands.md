Operand creation using the EZ Interface is analogous to defining options in that it uses a free function with the following general form:

`make_operand(mapped_key,[value],[constraints]);`

## mapped_key

The `mapped_key` is the key string to be used in the resulting `co::variable_map` after parsing. It must be present but can be any value including the mapped_key given in some other `make_operand` or `make_option`.

   For example:

   ```C++
   // make an operand with the my_operand_key
   co::options_group grp{
     make_operand("my_operand_key",...)
   };

   // assume parsing sees 2 operands
   co::variable_map vm = parse_arguments(grp,...);

   // num equals 2
   std::size_t num = vm.count("my_operand_key");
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

   Although the `value` parameter is optional it is mostly for completeness as if `value` is missing then the argument string associated with the operands is discarded. In this case, the mapped value in the resulting `co::variable_map` is a default-constructed `co::any`. This could be useful if you just want to know the number of operands an not actually do anything with the given string.

   If `value` is provided and an implicit value is set, no conversion from the argument string to the type `T` will be attempted. In this case, the value stored in the mapped `co::any` is the specified implicit value.

   For example:

   ```C++
   // discard the given argument string and just store default constructed `co::any` objects.
   co::options_group grp1{
     co::make_operand("my_key",...);
   };

   // attempt to convert the argument string to an integer throwing an error if conversion fails
   co::options_group grp2{
     co::make_operand("my_key",co::value<int>());
   };

   // discard the given argument string and always store the integer 42 in vm
   co::options_group grp3{
     co::make_operand("my_key",co::value<int>().implicit(42));
   };
   ```

The description fields are unused in the EZ Interface as operands are not printed during automatic help formatting.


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

   Setting `occurrences(n)` or `occurrences(n,m)` causes an error to be thrown unless exactly `n` or between `n` and `m` occurrences of the operand are seen. For example:

   ```C++
   co::option_description desc1 = co::make_operand("my_key",value<int>(),
     co::constrain().occurrences(2)); // exactly 2 occurrences of an integer operand
   co::option_description desc2 = co::make_operand("my_key",value<int>(),
     co::constrain().occurrences(3,4)); // exactly 3 or 4 occurrencesof an integer operand
   ```

   If `preempt` is set, this option or operand will be processed like usual but parsing will then cease. This is specifically useful for cases where operands can be verbs and use of a particular verb short circuits the remaining operands.

   Setting `mutually_exclusive` or `mutually_inclusive` to a list of the `co::variable_map` keys causes an error if those keys are present or not-present with this option in the `co::variable_map`. For example:

   ```C++
   co::option_description desc1 = co::make_operand("my_key",value<int>(),
     co::constrain().mutually_exclusive({"bar"})); // error if given with option or operand with key bar
   co::option_description desc2 = co::make_operand("my_key",value<int>(),
     co::constrain().mutually_inclusive({"baz"})); // error if not given with option or operand with key bad
   ```

   Setting `at_position` specifies where the options is allowed to be specified in the option sequence. Unlike options, this behavior is typical of how operands are used and are sometimes referred to as _positional\_arguments_. Position in this context is a counter that starts at zero and increases by one for every occurrence of _any_ operand. For example:

   ```C++
   co::options_group grp{
     co::make_operand("my_key1",value<std::string>(),co::constrain().at_position(1)),
     co::make_operand("my_key2",value<std::string>(),co::constrain().at_position(2)),
     co::make_operand("my_key3",value<std::string>(),co::constrain().at_position(3)),
   };

   co::variable_map vm;

   // given operands 'foo bar baz'
   vm = co::parse_arguments(grp,...); // error

   std::size_t n_foo = vm.count("my_key1"); // mapped_value is foo
   std::size_t n_bar = vm.count("my_key2"); // mapped_value is bar
   std::size_t n_baz = vm.count("my_key3"); // mapped_value is baz
   ```

   Setting `at_argument` specifies where the operand is allowed to be specified in the argument sequence. Like options, behavior is not very typical. Position in this context is a counter that starts at zero and increases by one for every occurrence of _either_ an option or an operand. For example:

   ```C++
   co::options_group grp{
     co::make_option("foo,f","foo flag"),
     co::make_operand("my_key",value<std::string>(),co::constrain().at_argumentn(3)),
   };

   co::variable_map vm;

   // given '--foo operand'
   vm = co::parse_arguments(grp,...); // error

   // given 'operand --foo --foo'
   vm = co::parse_arguments(grp,...); // error

   // given '--foo --foo --foo operand'
   vm = co::parse_arguments(grp,...); // OK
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

[Previous: Defining options](Defining-EZ-Interface-Options) | [Next: Custom Type Support](EZ-Interface-Custom-Type-Support)