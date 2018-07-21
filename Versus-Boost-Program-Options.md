Here is a list of differences, features, omissions on purpose, or things for someone transitioning from Boost's **program_options**. As before, namespace shortcuts are provided for readability. 

```C++
namespace co = cmd_options;
namespace po = boost::program_options;
```


1. [Implicit is not the same as default_value](#implicit-is-not-the-same-as-default_value)
1. [Value Composing is Not Supported](#value-composing-is-not-supported)
1. [Direct Value Assignment Accepts Functions](#direct-value-assignment-accepts-functions)
1. [There is No Such Thing as Multitoken](#there-is-no-such-thing-as-multitoken)
1. [Arguments to implicit options are POSIX/GNU conforming](#arguments-to-implicit-options-are-posixgnu-conforming)
1. [No built in configuration file parser](#no-built-in-configuration-file-parser)

### Implicit is not the same as default_value

Boost provides the value-semantic `value<T>()->default_value(...)` as in:

```C++
...
("config,c", 
  po::value<string>(&config_file)->default_value("multiple_sources.cfg"),
  "name of a file of a configuration.")
...
```

Using `default_value` ensures that the returned `variable_map` will _always_ contain the given key with the provided default value--even if the library never parses the option. This is very different from the behavior of `value<T>().implicit(...)` in `cmd_options` which allows option-arguments to be optional. For example:

```C++
co::make_option(",i,meaning_of_life",co::value<int>().implicit(42),
    "Description of option with an optional integer argument"),
```

Which means that if the option is not given, the returned `co::variable_map` will not contain the `meaning_of_life` key. If it is given without an argument, the stored `co::variable_map` will be `42`. If an argument _is_ provided, it will be whatever is given.

Although not POSIX-conforming, it does conform to GNU long option syntax and is very common across different utilities in the real world. To maintain POSIX conformance, simply do not use `implicit`.

The convenience provided by Boost's `default_value` is appealing but ultimately is only suited for a narrow set of use-cases. An example of where `default_value` causes issues is when one needs to know whether or not the option was provided with a value by the user or whether it was simply the default value? To generate an error message perhaps. Boost does provide a mechanism to issue a callback that could solve this problem but gets clunky fast and likely negates any simplicity provided by the `default_value` functionality. A more robust implementation would be to parse the given arguments and if the option was given, use it. If it wasn't given, use a predefined default value. To be fair, this alternative can also be used in **program_options**. For example:

```C++
co::options_group grp{
  co::make_option("config,c",co::value<std::string>(),
    "Name of a configuration file."),
};

co::variable_map vm = co::parse_arguments(...,config_grp);

// "multiple_sources.cfg" is the default
std::string config_file = "multiple_sources.cfg";
auto &&result = vm.lower_bound("config")'
if(result != vm.end())
  config_file = co::any_cast<std::string>(result->second);

// use config_file...
```

This allows almost all reasonable use-cases while adding only a slight additional burden (std::multimap access notwithstanding).

Another option would be to pre-populate a `co::variable_map` with all of the default values and provide it to `co::parse_arguments`. The returned `co::variable_map` could then be accessed knowing that it will always contain the required default keys.

### Value Composing is Not Supported

Boost's `program_options` has an attribute on `po::value<>` called _composing_ that from Boost's documentation which "tells the library that values from different sources should be composed together". This basically means that if this attribute is missing, each call to `po::store` with a different source will overwrite the previously-stored values in the variable map. For example from Boost's `multiple_sources.cpp`:

```C++
po::options_description config("Configuration");
config.add_options()
  ("optimization", po::value<int>(&opt)->default_value(10),
    "optimization level")
  ("include-path,I",
    po::value< vector<string> >()->composing(),
    "include path");
```

The `cmd_options` library does not have this attribute and the behavior is equivalent to having this option set in the `program_options` library. This was a design decision based on several factors.

The non-composing behavior in `program_options` is essentially asking the parser to delete the previous value of a particular option parsed in one store if it encounters the same option in a different store. The question becomes: "how do you know if this happened?" Similarly, composing behavior is asking to combine options parsed in one store with options parsed in another store. The question here is: how do you know which options came from which store if they are combined together?

Although there are certainly use-cases where simply overwriting or combining parsed options is perfectly acceptable, `cmd_options` pushes the handling of the desired behavior outside of the library to allow a larger number of use-cases without adding much additional burden. For example, consider an option that can be read from two different stores, simply read from each of the stores with an `option_description` using different `co::variable_map` keys. Not only is the ordering preserved (which set came from which store) but selection or combination is trivial.

```C++
namespace co = cmd_options;

// Used when parsing config files
co::options_group config_grp{
    co::make_option("foo,f,cfg-foo",co::value<std::string>(),
      "Description of the 'foo' option")
};

// assume given values from a config file
co::variable_map vm = co::parse_arguments(...,config_grp);

// Used when parsing main
co::options_group cmd_grp{
    co::make_option("foo,f,cmd-foo",co::value<std::string>(),
      "Description of the 'foo' option")
};

vm = co::parse_arguments(argv+1,argv+argc,cmd_grp,vm);
```

In this example, instances of `--foo` given in the config file can be accessed using the `cfg-foo` key and instances of `--foo` given in `main` can be accessed using the `cmd-foo` key. To mimic composing behavior from Boost's `program_options`, simply merge the contents of `cfg-foo` and `cmd-foo` together. To mimic the omission of the composing attribute, check the count of the `cmd-foo` keys. If non-zero, use the contents of the `cmd-foo` otherwise use the `cfg-foo` key. The value added by this approach is that users can inspect what came from where and whether or  not which store provided the final accepted values.

### Direct Value Assignment Accepts Functions

Boost's `value<T>` accepts a pointer to a value of type `T` in it's constructor thereby directly assigning the parsed value to the given reference. For example from Boost's documentation:

```C++
int opt;
po::options_description desc("Allowed options");
desc.add_options()
    ("help", "produce help message")
    ("optimization", po::value<int>(&opt)->default_value(10), 
  "optimization level")
    ("include-path,I", po::value< vector<string> >(), 
  "include path")
    ("input-file", po::value< vector<string> >(), "input file")
;
```

_"The "optimization" option shows two new features. First, we specify the address of the variable(&opt). After storing values, that variable will have the value of the option."_

The `cmd_options` library also supports this feature but also allows an arbitrary function callback to be supplied. For example:

```C++
int n = 99;
std::string bar_val = "****";

co::options_group grp{
    co::make_option("foo,f",co::value<int>([&](int _n){n=_n+1;}),
      "Description of the 'foo' option"),
    co::make_option("bar,b",co::value<std::string>(&bar_val),
      "Description of the 'bar' option")
};

// assume given --foo 42 --bar hello_world
co::variable_map vm = co::parse_arguments(...,grp);

assert(n == 100);
assert(bar_val == "hello_world");
```


### There is No Such Thing as Multitoken

Boost's `multitoken` attribute allows a single option to have multiple arguments. From Boost's documentation:

```C++
options_description desc;
desc.add_options()
    ("help", "produce help message")
    ("compression", value<string>(), "compression level")
    ("verbose", value<string>()->implicit_value("0"), "verbosity level")
    ("email", value<string>()->multitoken(), "email to send to")
    ;
```

_"For the last option, the value can span several tokens. For example, the following command line is OK:_"

```Shell
test --help --compression 10 --verbose --email beadle@mars beadle2@mars
```

The `multitoken` attribute on a `po::value<>` is not supported on purpose as it is not POSIX-conforming and the intention of the EZ interface is to conform to the POSIX and GNU extended options guidelines. In POSIX and GNU long option conforming syntax, `beadle2@mars` is strictly an operand in this context.

A reasonable, POSIX-conforming alternative would be to just enclose the entire email list in quotes so that it is a single option-argument and either 1) split the list after the options have been parsed (preferred) or 2) provide a custom value handler to split the email into a sequence (see advanced interface). For example:

```C++
co::options_group grp{
    co::make_option("email",co::value<std::string>(),
      "email to send to")
};

vm = co::parse_arguments(argv+1,argv+argc,grp,vm);

// split/parse/tokenize the string containing multiple
// emails given --email "beadle@mars beadle2@mars" 
```

### Arguments to implicit options are POSIX/GNU conforming

When using an implicit value in **program_options** the syntax is not POSIX/GNU conforming. For example, given:

```
int vlevel = 0;
po::options_description desc("Allowed options");
desc.add_options()
    ("help", "produce help message")
    ("optimization,o", po::value<int>(),
          "optimization level")
    ("verbose,v", po::value<int>(&vlevel)->implicit_value(1),
          "enable verbosity (optionally specify level)")
```

For some command line program `foo`, accepted syntax for the `optimization` switch are:

```
foo -o 42
```

and

```
foo -o42
```

But for the `verbose` option, the presence of the `implicit_value` means that a separate argument to the option is no longer accepted. For example given the program `foo`:

```
foo -v 1001
```

The '1001' here is interpreted as an operand and not the argument to `-v` so the value of `vlevel` remains `0`. To actually specify an argument to the option, you must use the long syntax:

```
foo -v1001
```

```
foo --verbose=1001
```

It isn't clear if this is the intended behavior of **program_options** or a bug but in any case, **cmd_options** works as expected. That is:

```
1> foo -v
2> foo -v 1001
3> foo -v1001
4> foo --verbose
5> foo --verbose 1001
6> foo --verbose=1001
```

In cases `1` and `4`, verbosity is the implicit value whereas all others it is `1001`.

### No built in configuration file parser

There is no built in configuration file parser in **cmd_options** and it is unlikely that there will be one in the future. This is on purpose.