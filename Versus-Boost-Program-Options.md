```C++
namespace po = boost::program_options;
```

### Value Composing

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

### Direct Value Assignment

Boost's `value<T>` accepts a reference to a value of type `T` as it' constructor thereby directly assigning the parsed value to the given reference. For example from Boost's documentation:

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

The `cmd_options` library does not directly support this behavior at this time. Although it shouldn't impact overall functionality as it ultimately just provides local access to a parsed value instead of accessing the (potentially implicit) value through the returned `po::variable_map`.


### Multitoken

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

The `multitoken` attribute on a `po::value<>` is not supported on purpose as it is not POSIX-conforming and the intention of the EZ interface is to conform to the POSIX and GNU extended options guidelines. In POSIX-conforming
option syntax, `beadle2@mars` is strictly an operand in this context.