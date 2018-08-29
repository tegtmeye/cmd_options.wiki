The documentation for Boost's **program_options** provides an example that demonstrates how to accept custom types as stored values in the `variable_map` as well as validating option argument input. As of this writing, it could be found under `example/regex.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_regex.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_regex.cc).

This example is approximately the same number of lines of code and complexity between the two libraries. Some basic differences between the two libraries are discussed in the previous examples. Additional differences found in this example are:

1. As previously mentioned, the syntax for defining an option is different between **program_options** and **cmd_options**. It is reprinted here to highlight the custom type `magic_number`.

   **program_options**:
   ```C++
   ...
   ("magic,m", value<magic_number>(), 
        "magic value (in NNN-NNN format)")
   ...
   ```

   **cmd_options**:
   ```C++
   ...
   co::make_option("magic,m",co::value<magic_number>(),
     "magic value (in NNN-NNN format)",co::constrain().occurrences(0,1))
   ...
   ```

1. Parsing the command line string into the custom `magic_number` type is different between **program_options** and **cmd_options**. In the **program_options** example, the translation and construction of the new type is handled by overloading the `validate` function although the documentation states that translation is also available via overloading the `operator>>` function. In any case, the documentation on how this is accomplished is poor.

   **program_options**:
   ```C++
   /* Overload the 'validate' function for the user-defined class.
     It makes sure that value is of form XXX-XXX 
     where X are digits and converts the second group to an integer.
     This has no practical meaning, meant only to show how
     regex can be used to validate values.
   */
   void validate(boost::any& v, 
                 const std::vector<std::string>& values,
                 magic_number*, int)
   {
      static regex r("\\d\\d\\d-(\\d\\d\\d)");

      using namespace boost::program_options;

      // Make sure no previous assignment to 'a' was made.
      validators::check_first_occurrence(v);
      // Extract the first string from 'values'. If there is more than
      // one string, it's an error, and exception will be thrown.
      const string& s = validators::get_single_string(values);

      // Do regex match and convert the interesting part to 
      // int.
      smatch match;
      if (regex_match(s, match, r)) {
          v = any(magic_number(lexical_cast<int>(match[1])));
      } else {
          throw validation_error(validation_error::invalid_option_value);
      }        
   }
   ```

   In **cmd_options**, there are also two ways to handle translation of custom types. For full documentation on this functionality provided by the EZ Interface see [Custom Type Support](Custom-Type-Support). Although not a direct comparison, this example uses overloading `operator>>` and `operator<<` as it is generally the preferred method and it illustrates an easy error pitfall. To handle a custom type, simply provide an appropriately overloaded `operator>>` and `operator<<`. The output `operator<<` is needed because the EZ Interface provides automatic support for descriptions of implicit values.

   **cmd_options**:
   ```C++
   inline std::istream & operator>>(std::istream &in, magic_number &rhs)
   {
     static std::regex r("\\d\\d\\d-(\\d\\d\\d)");

     std::istreambuf_iterator<char> first(in);
     std::istreambuf_iterator<char> last;
     std::string s(first,last);

     std::smatch match;
     if(!std::regex_match(s,match,r))
       throw std::invalid_argument(s);
     else {
       rhs = magic_number{std::stoi(match[1])};
     }

     return in;
   }

   inline std::ostream & operator<<(std::ostream &out, const magic_number &rhs)
   {
     return (out << rhs.n);
   }
   ```

   This example illustrates an important aspect of translation--error handling propagation. Notice that a temporary string `s` is created using `std::istreambuf_iterator` rather than using `in >> s;`. A source of error is forgetting that the *entire* contents of `in` must be consumed and not just the first whitespace-separated token. If an error is discovered, throw the appropriate exception from within the overloaded `operator>>`. The EZ Interface will wrap the exception in a `co::invalid_argument_error` which also contains the operator or operand position as well as the total argument number that can be used in user diagnostic messages. See [Error Handling](Error-Handling) for further information.

   Another mechanism for translating the argument into a custom type is available in the EZ Interface similar to the one used in the **program_options** example. In **cmd_options**, this mechanism is intended to be used when overloading `operator>>` is unavailable or when dealing with [Unicode](Unicode-Support). Basically, just provide an overloaded version of the `co::convert_value<>` template with your custom type with static `from_string` and `to_string` member functions. The library calls these functions when translating needs to take place. The built-in version simply calls `operator<<` and `operator>>`. That is to say:

      1. Translation needs to take place. `co::convert_value<T>::from_string` is called. 
      1. If a user-defiend, overloaded version exists, it will be chosen, else
      1. If one doesn't exist, the built-in one will be called that simply calls `operator>>`, else
      1. If a user-defined, overloaded `operator>>` exists, it will be chosen, else
      1. Compilation error

   See [Custom Type Support](Custom-Type-Support) for full documentation but an equivalent translation for this example is:

   ```C++
   template<>
   struct co::convert_value< magic_number > {
     static magic_number from_string(const std::string &str)
     {
       ...
     }

     static void to_string(std::string &str, const magic_number &val)
     {
       ...
     }
   };
   ```

   
[Previous: Boost Program Options Options Description](Boost-Program-Options-Options-Description) | [Next: Boost Mutual Exclusion and Dependency](Boost-Mutual-Exclusion-And-Dependency)