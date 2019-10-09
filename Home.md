# cmd_options

This is a header-only options parser to specifically address limitations of other common parsers in an easy-to-use syntax while taking advantage of language features available in C++11.

Current support is for *nix although there should be no reason it cannot support Windows as well. If there are folks interested in this capability, please contact me.

Licensing is permissive BSD 3-clause. If this bothers you and you would like to use it under a different licensing model, let me know. I generally don't care as long as someone doesn't claim they wrote something that they didn't.

## For the impatient

1. Ensure you are using at least a C++11 compliant compiler. If using C++11 then you must compile against a recent (>1.55) version of [boost::any](http://www.boost.org). If you are compiling with C++17 or greater then there are no external dependancies. All code lives in the `cmd_options` namespace.
1. Do one of two things:
   1. Drop the cmd_options.h file into your project. Or,
   1. Install the header file in the standard [GNU autotool](https://en.wikipedia.org/wiki/GNU_Build_System) fashion and make sure your project's include path references this location. If you need boost because you are compiling under C++11 and boost is installed in a non-standard location, add the option `--with-boost=DIR` to `./configure` where `DIR` is the correct path to your boost installation.

      ```Shell
      ./configure --prefix=/path/to/installation/dir # and possibly --with-boost=/path/to/boost
      make
      make install
      ```
3. In your code, create an `options_group` that describes how you want the options to be parsed. This is simply a `std::vector` of `option_descriptions`---one for each option or operand. Functions assist in the creation for the most common use cases. For example:

   ```C++
   namespace co = cmd_options;

   co::options_group grp{
     /*
       Accepts --help and -h without an argument. If seen, stop further
       options parsing
     */
     co::make_option("help,h","Display a help message",
       co::constrain().preempt()),

     /*
       Accepts --foo <arg> or -f <arg> with a required string argument.
       This option can be given any number of times.
     */
     co::make_option("foo,f",co::value<std::string>(),
       "Description of option that requires a string argument"),

     /*
       Accepts --bar or -b strictly without and argument
       This option can be only be given 0 or 1 time
     */
     co::make_option("bar,b","Description of option without an argument",
       co::constrain().occurrences(0,1)),

     /*
       Accepts -i <arg> or -i with an optional int argument indexed in
       the resulting multimap by the 'meaning_of_life' key. If the
       argument is not provided, the mapped value will default 42.
       This option can be given zero or one time.
     */
     co::make_option(",i,meaning_of_life",co::value<int>().implicit(42),
       "Description of option with an optional integer argument",
       co::constrain().occurrences(0,1)),

     /*
       Specify a non-optional operand at index position 0 only. The
       mapped value is a string.
     */
     co::make_operand("operand1",co::value<std::string>(),
       co::constrain().at_position(0).occurrences(1)),

     /*
       Specify an optional operand at index position 1 only. The
       mapped value is a string. If this operand is given, '-i' cannot
       also be given.
     */
     co::make_operand("operand2",co::value<std::string>(),
       co::constrain().at_position(1).mutually_exclusive({"meaning_of_life"})),

     /*
       Accepts an optional operand in any position but since it is
       assigned to the options group after 'operand1' and 'operand2',
       it is only considered in the position index 2 and greater. The
       mapped value is a string. This operand can be given any number
       of times if it is, '--bar' must also be given.
     */
     co::make_operand("operand3",co::value<std::string>(),
       co::constrain().mutually_inclusive({"bar"})),
   };
   ```

4. Once the option group has been created, simply pass it to the `parse_arguments` function along with an iterator to the first and last arguments to parse. If parsing the program options passed in to `main` remember that the first argument is the program name. If no errors exist, the result will be returned in a `std::multimap<key_string,{boost-or-std}::any>`. For convenience this has been typedefed to `variable_map` which you can use if you want to. The results can be examined using standard std::multimap access.

   ```C++
   // parse the options and put into the variable map. Don't forget that
   // the first argument (argv[0]) is the program name!
   co::variable_map vm = co::parse_arguments(argv+1,argv+argc,grp);

   if(vm.count("help")) {
     std::cout << co::to_string(grp) << "\n";
     return 0;
   }

   auto range = vm.equal_range("foo");
   for (auto i = range.first; i != range.second; ++i) {
     std::cout << i->first << " was given: "
       << co::any_cast<std::string>(i->second) << '\n';
   }

   range = vm.equal_range("meaning_of_life");
   for (auto i = range.first; i != range.second; ++i) {
     std::cout << i->first << " was given: "
       << co::any_cast<int>(i->second) << '\n';
   }

   range = vm.equal_range("operand1");
   for (auto i = range.first; i != range.second; ++i)
     std::cout << i->first << " was given: "
       << co::any_cast<std::string>(i->second) << '\n';

   range = vm.equal_range("operand2");
   for (auto i = range.first; i != range.second; ++i)
     std::cout << i->first << " was given: "
       << co::any_cast<std::string>(i->second) << '\n';

   range = vm.equal_range("operand3");
   for (auto i = range.first; i != range.second; ++i)
     std::cout << i->first << " was given: "
       << co::any_cast<std::string>(i->second) << '\n';
   ```

5. Error handling is through specific exceptions intended to generically provide details of what the errors was. Conversion and deeper exceptions can be handled through c++11 nested exceptions. For example, the following could be easily customized for internationalization through GNU gettext.


   ```C++
   catch(const co::unknown_option_error &ex) {
     std::cerr << "unrecognized option '" << argv[ex.argument()+1] << "'\n"
       << "Try 'impatient --help' for more information.\n";
   }
   catch(const co::missing_argument_error &ex) {
     std::cerr << "option '" << argv[ex.argument()+1]
       << "' requires an argument\n"
       << "Try 'impatient --help' for more information.\n";
   }
   catch(const co::unexpected_argument_error &ex) {
     std::cerr << "option '" << argv[ex.argument()+1]
       << "' doesn't allow an argument\n"
       << "Try 'impatient --help' for more information.\n";
   }
   catch(const co::invalid_argument_error &ex) {
     std::string nested_msg;
     try {
       std::rethrow_if_nested(ex);
     }
     catch(const std::exception& nested) {
       nested_msg = nested.what();
     }
     catch(...) {
       nested_msg = "unknown error";
     }

     std::cerr << "invalid argument to '" << argv[ex.argument()+1] << "', "
       << nested_msg.c_str() << "\n"
       << "Try 'impatient --help' for more information.\n";
   }
   catch(const co::unexpected_operand_error &ex) {
     std::cerr << "unexpected operand '" << argv[ex.argument()+1] << "'\n"
       << "Try 'impatient --help' for more information.\n";
   }
   catch(const co::occurrence_error &ex) {
     if(ex.min() == ex.max()) {
       std::cerr << ex.mapped_key()
         << " must be provided exactly " << ex.max() << " time"
         << (ex.max() == 1?"":"s") << ", received "
         << ex.occurrences() << "\n";
     }
     else if(ex.min() == 0) {
       std::cerr << ex.mapped_key()
         << " cannot be provided more than " << ex.max() << " time"
         << (ex.max() == 1?"":"s") << ", received "
         << ex.occurrences() << "\n";
     }
     else if(ex.max() == std::numeric_limits<std::size_t>::max()) {
       std::cerr << ex.mapped_key()
         << " must be provided a minimum of " << ex.min() << " time"
         << (ex.min() == 1?"":"s") << ", received "
         << ex.occurrences() << "\n";
     }
     else {
       std::cerr << ex.mapped_key()
         << " must be provided a minimum of " << ex.min() << " but no more than "
         << ex.max() << " time" << (ex.max() == 1?"":"s") << ", received "
         << ex.occurrences() << "\n";
     }

     std::cerr << "Try 'impatient --help' for more information.\n";
   }
   catch(const co::mutually_exclusive_error &ex) {
     std::cerr << ex.mapped_key() << " cannot be used with "
       << ex.exclusive_mapped_key() << "\n"
       << "Try 'impatient --help' for more information.\n";
   }
   catch(const co::mutually_inclusive_error &ex) {
     std::cerr << ex.mapped_key() << " must be used with "
       << ex.inclusive_mapped_key() << "\n"
       << "Try 'impatient --help' for more information.\n";
   }
   ```

Full source can be found under [examples/impatient.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/impatient.cc)

   Building and executing with the following arguments yields:

   ```shell
   $ ./impatient a
   operand1 was given: a

   $ ./impatient a b
   operand1 was given: a
   operand2 was given: b

   $ ./impatient a b c d e
   operand3 must be used with bar
   Try 'impatient --help' for more information.

   $ ./impatient -f
   option '-f' requires an argument
   Try 'impatient --help' for more information.

   $ ./impatient -f farg
   operand1 must be provided exactly 1 time, received 0
   Try 'impatient --help' for more information.

   $ ./impatient -f farg a
   foo was given: farg
   operand1 was given: a

   $ ./impatient -f farg a b
   foo was given: farg
   operand1 was given: a
   operand2 was given: b

   $ ./impatient -f farg a b c
   operand3 must be used with bar
   Try 'impatient --help' for more information.

   $ ./impatient -f farg a b --bar c
   foo was given: farg
   operand1 was given: a
   operand2 was given: b
   operand3 was given: c

   $ ./impatient -i -f farg a b --bar c
   operand2 cannot be used with meaning_of_life
   Try 'impatient --help' for more information.
   ```

   Automatic formatting of the options is also supported:

   ```
   > ./impatient -h

     --help,-h               Display a help message
     --foo,-f <arg>          Description of option that requires a string
                             argument
     --bar,-b                Description of option without an argument
     -i <arg=42>             Description of option with an optional integer
                             argument
   ```


A few items of note:

1. If no constraint on the number of occurrences was given, each option and operand could be given any number of times in any order. This is exactly the opposite behavior of Boost's **program_options** library where the default is to only allow it once and allowing an unlimited number of occurrences must be explicitly enabled.

1. For duplicate keys, the order it appears in the `variable_map` (ie `std::multimap`) is the order in which the option or operand was given (C++11 guarantee). In the EZ interface, the third argument delimited by a comma in the option_spec is the mapped key if provided, the long_name if the mapped_key is not provided (GNU extended option handling) and the long_name is, and the short name otherwise (POSIX strict). For operands, the key is the one provided in the `make_operand` function.

1. If an invalid option is given or the value cannot be converted to the requested type, an exception is thrown. See [error handling.](Error-Handling)

1. There are several ambiguities that exist when dealing with options parsing. While this library chooses to deal with these ambiquities using the principle of least surprise, you will no doubt find established tools that behave differently for both other established tools as well as how `cmd_options` handles them. A brief list is below:

   1. Handling of 'short circuit' options like `--help` and `--version`. This is more of a underspecified help message than parsing ambiguity. For example, typing `$ gcc --help` outputs `Usage: gcc [options] file...` but that clearly wasn't the case because the otherwise required 'file' operand wasn't provided. That is, providing `--help` terminated further option processing to just print the help message and exit ignoring that `file` wasn't given. This library provides a `preempt` constraint that will stop further argument processing.

   1. Handling missing option arguments in the presence of other options. Given the following:

      ```shell
      $ my_utility --foo --bar
      ```

      What is the proper behavior if the option `--foo` requires an argument? Should the value of the argument to `--foo` be the string `--bar`? This behavior is seen in many common utilities. Alternatively, should the the options parser recognize `--bar` is also an option and complain that `--foo` requires and argument but none was given? This behavior is also common. For better or worse, `cmd_options` will throw an error that an argument was required but none was given because it is the least suprising behavior. The downside is that if you need an option to be able to accept an argument that looks like another option, you will need to use the advanced interface to do it.

1. The library provides much more functionality to include strict POSIX or GNU-style argument syntax, constraints on the number of argument or operands, option and operand mutual inclusion and exclusion, implied options and operands (i.e. if --foo implies --bar). Additionally, a low-level API is exposed that allows significant customization of option and operand handling while still integrating into the standard interface.

[Next: Introduction](Introduction)
