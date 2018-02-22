# cmd_options

I wrote this header-only options parser to specifically address limitations of other common parsers in an easy-to-use syntax while taking advantage of language features available in c++11.

Current support is for *nix although there should be no reason it cannot support Windows as well. If there are interested folks in this capability, please contact me.

Licensing is permissive BSD 3-clause. If this bothers you and you would like to use it under a different licensing model, let me know. I generally don't care as long as someone doesn't claim they wrote something that they didn't.

## For the impatient

1. Ensure you are using at least a c++11 compliant compiler. If using c++11 then you must compile against a recent (>1.55) version of [boost::any](http://www.boost.org). If you are compiling with c++17 or greater then there are no external dependancies. All code lives in the `cmd_options` namespace.
1. Do one of two things:
   1. Drop the cmd_options.h file into your project. Or,
   1. Install the header file in the standard [GNU autotool](https://en.wikipedia.org/wiki/GNU_Build_System) fashion and make sure your project's include path references this location. If you need boost because you are compiling under c++11 and boost is installed in a non-standard location, add the option `--with-boost=DIR` to `./configure` where `DIR` is the correct path to your boost installation.

      ```Shell
      ./configure --prefix=/path/to/installation/dir # and possibly --with-boost=/path/to/boost
      make
      make install
      ```
3. In your code, create an `options_group` that describes how you want the options to be parsed. This is simply a `std::vector` of `option_descriptions`---one for each option or operand. Functions assist in the creation for the most common use cases. The following accepts any number of: `--foo (or -f) -b <arg> -i [arg] operand`.

   ```c++
   namespace co = cmd_options;

   co::options_group grp{
     // accepts --help and -h without an argument
     co::make_option("help,h","Display a help message"),

     // accepts -b <arg> The mapped value is a string
     co::make_option(",b",co::value<std::string>(),
       "Description of option that requires a string argument"),

     // accepts -i <arg> or -i The mapped value is an int with default 42
     co::make_option(",i",co::value<int>().implicit(42),
       "Description of option with an optional integer argument"),

     // accepts an operand in any position. The mapped value is a string
     co::make_operand("Description of this operand that takes a string",
       co::value<std::string>())
   };
   ```

4. Once the option group has been created, simply pass it to the `parse_arguments` function along with an iterator to the first and last arguments to parse. If parsing the program options passed in to `main` remember that the first argument is the program name. If no errors exist, the result will be returned in a `std::multimap<key_string,{boost-or-std}::any>`. For convenience this has been typedefed to `variable_map` which you can use if you want to. The results can be examined using standard std::multimap access.

   ```c++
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

     auto brange = vm.equal_range("b");
     if(brange.first != brange.second)
       std::cout << "-b has given values:\n";
     else
       std::cout << "-b was not provided\n";
     for (auto i = brange.first; i != brange.second; ++i) {
       std::cout << "  " << i->first << ": "
         << co::any_cast<std::string>(i->second) << '\n';
     }

     auto irange = vm.equal_range("i");
     if(irange.first != irange.second)
       std::cout << "-i has given values:\n";
     else
       std::cout << "-i was not provided\n";
     for (auto i = irange.first; i != irange.second; ++i)
       std::cout << "  " << i->first << ": "
         << co::any_cast<int>(i->second) << '\n';

     auto orange = vm.equal_range("");
     if(orange.first != orange.second)
       std::cout << "Operands have values:\n";
     else
       std::cout << "An operand was not provided\n";
     for (auto i = orange.first; i != orange.second; ++i)
       std::cout << "  " << i->first << ": "
         << co::any_cast<std::string>(i->second) << '\n';
  
     return 0;
   }
   ```

   Building and executing with the following arguments yields:

   ```
   > ./impatient --foo -b arg -i -i 99 -i -i 77 op1 op3 op2

   --foo or -f was given 1 times
   -b has given values:
     b: arg
   -i has given values:
     i: 42
     i: 99
     i: 42
     i: 77
   Operands have values:
     : op1
     : op3
     : op2
   ```

   Automatic formatting of the options is also supported:

   ```
   > ./impatient -h

   --help,-h                 Display a help message
   -b arg                    Description of option that requires a string
                             argument
   -i [arg=<42>]             Description of option with an optional integer
                             argument
   ```

This example source can be found under [examples/impatient.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/impatient.cc)

A few items of note: since no constraint on the number of occurrences was given, each option and operand could be given any number of times in any order. The EZ interface uses GNU extended option processing by default. Additionally, the order it appears in the variable_map (std::multimap) is the order in which the option or operand was given. In the EZ interface, the long name is the mapped key in the variable map if it exists, otherwise it is the short name. Notice that by default the mapped key for an operand is the empty string.

If an invalid option is given or the value cannot be converted to the requested type, an exception is thrown. See [error handling.](Error-Handling)

The library provides much more functionality to include strict POSIX or GNU-style argument syntax, constraints on the number of argument or operands, option and operand mutual inclusion and exclusion, implied options and operands (i.e. if --foo implies --bar). Additionally, a low-level API is exposed that allows significant customization of option and operand handling while still integrating into the standard interface.

[Next: Introduction](Introduction)