The documentation for Boost's **program_options** includes an example intended to show GNU's GCC-style option parsing. As of this writing, it could be found under `example/custom_syntax.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_custom_syntax.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_custom.cc).

This example is approximately the same number of lines of code and complexity between the two libraries. Some basic differences between the two libraries are discussed in the previous examples. The only major difference is the specific function that overrides the default option syntax parsing and how it is called. As a postfix, the **program_options** example doesn't truly handle GCC-syle, `-fno-` options parsing and illustrating this exposes some of **program_options** limitations.

To add custom syntax to **program_options**, an _additional parser_ must be created that takes the raw input string and returns the resulting option name and value as a `std::pair<td::string,std::string>` or an default constructed `std::pair` if not. This additional parser must then be added to the top-level parser before processing the argument sequence.

**program_options**:
```C++
pair<string, string> reg_foo(const string& s)
{
    if (s.find("-f") == 0) {
        if (s.substr(2, 3) == "no-")
            return make_pair(s.substr(5), string("false"));
        else
            return make_pair(s.substr(2), string("true"));
    } else {
        return make_pair(string(), string());
    }    
}
...

  store(command_line_parser(ac, av).options(desc).extra_parser(reg_foo)
        .run(), vm);
...
```

Equivalent behavior is accomplished in **cmd_options** by installing a custom _unpack function_ using the Advanced Interface:

**cmd_options**
```C++
co::option_pack unpack_f(const std::string &s)
{
  if (s.find("-f") == 0) {
    if (s.substr(2, 3) == "no-")
      return co::option_pack{true,true,"-",s.substr(5),{},"false"};
    else
      return co::option_pack{true,true,"-",s.substr(2),{},"true"};
  }

  return co::unpack_gnu<true,char>(s);
}
...
  co::option_description bar_desc =
    co::make_option("foo", co::value<std::string>(),
      "just an option", co::constrain().occurrences(0,1));
  bar_desc.unpack_option = unpack_f;
...
  co::options_group desc{
    ...
    bar_desc
  };
```

This example highlights a few major differences between **program_options** and **cmd_options**. In **program_options**, the custom parser overrides built-in POSIX and GNU-style behavior which although sounds convenient, actually introduces some side effects. For example, in the **program_options** example, if `-ffoo` or `-fno-foo` is encountered, the custom parser intercepts the option and returns the option `foo` with the value of `true` or `false` depending on whether or not `no-` was present. This is the intended behavior. However, if `--foo` is encountered, normal option parsing is done. That is:

```Shell
> custom_syntax -ffoo
> custom_syntax -fno-foo
> custom_syntax --foo true
> custom_syntax --foo false
> custom_syntax --foo=blah
```

Are all valid command line options in **program_options** `custom_syntax`. This behavior is replicated in **cmd_options** by returning `co::unpack_gnu<true,char>(s)` if the `-f[no-]foo` fails. However, many GCC-syle, `-fno-` options do not have GNU-extended syntax-equivalents e.g. --foo. How to replicate a custom syntax without the POSIX or GNU-extended option fallback behavior in **program_options** is not clear. In **cmd_options**, if true GCC-style `-fno-` syntax is desired, simply replace the `co::unpack_gnu<true,char>(s)` with `co::option_pack{false}` in **cmd_options** 

Another major difference between **program_options** and **cmd_options** is how the custom behavior is added to the parsing. In **program_options**, each options must be added to `options_description` and then a custom parser for each must be added to the top-level parser which can be tiring if there are many, many, custom parsers for different options. For example, as of this writing, GCC accepts over 100 `-f` style options. Conversely the unpack function gets installed directly in each option added to the `options_group` in **cmd_options** which lends itself easily to a wrapper function.

## GCC-style options processing

While these two examples are functionally equivalent, it isn't really GCC-style options processing (if that is the goal). As of this writing, each of the GCC-style `-f`-style long options are valid:

```Shell
> -ffoo          # key: 'foo', value: 'true', --foo is invalid
> -fno-foo       # key: 'foo', value: 'false', --foo is invalid
> -ffoo=bar       # key: 'foo', value: 'bar', --foo is invalid
```

See [Alternative Option Syntax](Alternative-Option-Syntax) for examples on how to achieve this style of argument parsing with **cmd_options**.

[Previous: Boost Mutual Exclusion and Dependency](Boost-Mutual-Exclusion-And-Dependency) | [Next: ??](??)