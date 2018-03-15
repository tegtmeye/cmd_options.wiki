```C++
namespace po = boost::program_options;
```

### Value Composing

Boost's `program_options` has an attribute on `po::value<>` called _composing_ that from Boost's documentation which "tells the library that values from different sources should be composed together". This basically means that if this attribute is missing, each call to `po::store` with a different source will overwrite the previously-stored values in the variable map.

The `cmd_options` library does not have this attribute and the behavior is equivalent to having this option set in the `program_options` library. This was a design decision based on several factors:

1. The composing behavior in `program_options` is essentially asking the parser to delete the previous value of a particular key if it parses a particular option and leave the key alone if not. The question becomes: "how do you know if this happened?" In `program_options` "multiple_sources" example, the composing flag is set and the `program_options` parser reads both a configuration file and the command-line arguments. In this example, if the user provides the `-I` flag, it overwrites any value read in from the configuration file.
1. 