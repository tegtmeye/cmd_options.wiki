# cmd_options

I wrote this header-only options parser to specifically address limitations of other common parsers in an easy-to-use syntax while taking advantage of language features available in C++11.

Current support is for *nix although there should be no reason it cannot support Windows as well. If there are interested folks in this capability, please contact me.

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
3. In your code, create an `options_group` that describes how you want the options to be parsed. This is simply a `std::vector` of `option_descriptions`---one for each option or operand. Functions assist in the creation for the most common use cases. The following accepts any number of: `--foo (or -f) -b <arg> -i [arg] operand`.

   ```C++
   namespace co = cmd_options;

   co::options_group grp{
     // accepts --help and -h without an argument
     co::make_option("help,h","Display a help message"),

     // accepts --foo <arg> or -f <arg> The mapped value is a string
     co::make_option("foo,f",co::value<std::string>(), 
       "Description of option that requires a string argument"),

     // accepts -i <arg> or -i The mapped value is an int with default 42
     // indexed by the 'meaning_of_life' key
     co::make_option(",i,meaning_of_life",co::value<int>().implicit(42),
       "Description of option with an optional integer argument"),

     // accepts an operand in any position. The mapped value is a string
     co::make_operand("operand_key",co::value<std::string>())
   };
   ```

4. Once the option group has been created, simply pass it to the `parse_arguments` function along with an iterator to the first and last arguments to parse. If parsing the program options passed in to `main` remember that the first argument is the program name. If no errors exist, the result will be returned in a `std::multimap<key_string,{boost-or-std}::any>`. For convenience this has been typedefed to `variable_map` which you can use if you want to. The results can be examined using standard std::multimap access.

   ```C++
   int main (int argc, char *argv[])
   {
     namespace co = cmd_options;

     co::option_group grp{...}; // as above

    // parse the options and put into the variable map. Don't forget that
    // the first argument (argv[0]) is the program name!
    co::variable_map vm = co::parse_arguments(argv+1,argv+argc,grp);

    if(vm.count("help")) {
      std::cout << co::to_string(grp) << "\n";
      return 0;
    }

    auto brange = vm.equal_range("foo");
    for (auto i = brange.first; i != brange.second; ++i) {
      std::cout << i->first << " was given: "
        << co::any_cast<std::string>(i->second) << '\n';
    }

    auto irange = vm.equal_range("meaning_of_life");
    for (auto i = irange.first; i != irange.second; ++i) {
      std::cout << i->first << " was given: "
      << co::any_cast<int>(i->second) << '\n';
    }

    auto oprange = vm.equal_range("operand_key");
    for (auto i = oprange.first; i != oprange.second; ++i)
      std::cout << i->first << " was given: "
        << co::any_cast<std::string>(i->second) << '\n';

    return 0;
   }
   ```

   Building and executing with the following arguments yields:

   ```
   > ./impatient --foo bar -i -i 99 -i -i 77 op1 op3 op2

   foo was given: bar
   meaning_of_life was given: 42
   meaning_of_life was given: 99
   meaning_of_life was given: 42
   meaning_of_life was given: 77
   operand_key was given: op1
   operand_key was given: op3
   operand_key was given: op2
   ```

   Automatic formatting of the options is also supported:

   ```
   > ./impatient -h

     --help,-h               Display a help message
     --foo,-f <arg>          Description of option that requires a string
                             argument
     -i <arg=42>             Description of option with an optional integer
                             argument
   ```

This example source can be found under [examples/impatient.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/impatient.cc)

A few items of note:

1. since no constraint on the number of occurrences was given, each option and operand could be given any number of times in any order. This is exactly the opposite behavior of Boost's **program_options** library where the default is to only allow it once and allowing an unlimited number of occurrences must be explicitly enabled.

1. For any key, the order it appears in the `variable_map` (`std::multimap`) is the order in which the option or operand was given (C++11 guarantee). In the EZ interface, the third argument delimited by a comma in the option_spec is the mapped key if provided, the long_name if the mapped_key is not provided (GNU extended option handling) and the long_name is, and the short name otherwise (POSIX strict). For operands, the key is the one provided in the `make_operand` function.

1. If an invalid option is given or the value cannot be converted to the requested type, an exception is thrown. See [error handling.](Error-Handling)

1. The library provides much more functionality to include strict POSIX or GNU-style argument syntax, constraints on the number of argument or operands, option and operand mutual inclusion and exclusion, implied options and operands (i.e. if --foo implies --bar). Additionally, a low-level API is exposed that allows significant customization of option and operand handling while still integrating into the standard interface.

[Next: Introduction](Introduction)