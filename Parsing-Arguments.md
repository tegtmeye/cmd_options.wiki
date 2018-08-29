There are two types of argument parsing: complete and incremental. Complete simply parses the given argument sequence given an `co::options_group` and returns a new `co::variable_map` with the results. Incremental parsing defers constraint checking provided in the `co::options_group` returning a new, possibly constraints-violating `co::variable_map`. This is useful for parsing arguments from multiple places but only checking for final correctness at the end. In each case, you can provide an existing, possibly constraints-violating `co::variable_map` as a starting point whose contents will be merged into the returned `co::variable_map`.

## Complete Argument Processing

Complete argument processing is provided by one of the following free functions:

```C++
/*
   parse arguments stored in first,last against the descriptions in grp
   returning a new co::variable_map with the results. End of options is
   recognized as a double hyphen '--' as per POSIX
*/
template<typename BidirectionalIterator>
co::variable_map parse_arguments(BidirectionalIterator first,
  BidirectionalIterator last, const co::options_group &grp);

/*
   parse arguments stored in first,last against the descriptions in grp
   starting from the contents stored in vm returning a new
   co::variable_map with the results. End of options is recognized as a
   double hyphen '--' as per POSIX
*/
template<typename BidirectionalIterator>
co::variable_map parse_arguments(BidirectionalIterator first,
  BidirectionalIterator last, const co::options_group &grp,
  const co::variable_map &vm);

/*
   parse arguments stored in first,last against the descriptions in grp
   using using the string stored in end_of_options as the end of options
   indicator returning a new co::variable_map with the results.
*/
template<typename BidirectionalIterator>
co::variable_map parse_arguments(BidirectionalIterator first,
  BidirectionalIterator last, const co::options_group &grp,
  const std::string &end_of_options);

/*
   parse arguments stored in first,last against the descriptions in grp
   starting from the contents stored in vm returning a new
   co::variable_map with the results. End of options is determined by
   the string value stored in end_of_options
*/
template<typename BidirectionalIterator>
co::variable_map parse_arguments(BidirectionalIterator first,
  BidirectionalIterator last, const co::options_group &grp,
  const co::variable_map &vm, const std::string &end_of_options);
```

In each case, the returned `co::variable_map` will be checked for compliance against all constraints defined in the given `co::options_group`.


## Incremental Argument Processing

Incremental argument processing is provided by one of the following free functions:

```C++
/*
   parse arguments stored in first,last against the descriptions in grp
   returning a new co::variable_map with the results. End of options is
   recognized as a double hyphen '--' as per POSIX
*/
template<typename BidirectionalIterator>
co::variable_map parse_incremental_arguments(BidirectionalIterator first,
  BidirectionalIterator last, const co::options_group &grp);

/*
   parse arguments stored in first,last against the descriptions in grp
   starting from the contents stored in vm returning a new
   co::variable_map with the results. End of options is recognized as a
   double hyphen '--' as per POSIX
*/
template<typename BidirectionalIterator>
co::variable_map parse_incremental_arguments(BidirectionalIterator first,
  BidirectionalIterator last, const co::options_group &grp,
  const co::variable_map &vm);

/*
   parse arguments stored in first,last against the descriptions in grp
   using using the string stored in end_of_options as the end of options
   indicator returning a new co::variable_map with the results.
*/
template<typename BidirectionalIterator>
co::variable_map parse_incremental_arguments(BidirectionalIterator first,
  BidirectionalIterator last, const co::options_group &grp,
  const std::string &end_of_options);

/*
   parse arguments stored in first,last against the descriptions in grp
   starting from the contents stored in vm returning a new
   co::variable_map with the results. End of options is determined by
   the string value stored in end_of_options
*/
template<typename BidirectionalIterator>
co::variable_map parse_incremental_arguments(BidirectionalIterator first,
  BidirectionalIterator last, const co::options_group &grp,
  const co::variable_map &vm, const std::string &end_of_options);
```

In each case, the returned `co::variable_map` may be constraints-violating as it is not checked for compliance against the constraints defined in the given `co::options_group`.


## Multiple Incremental Parsing

Arguments can be incrementally or completely parsed any number of times in any order specific to your needs. For example, incrementally parsing options from a configuration file, then environmental variables, and finally completely parsing the main function. This can be done several ways depending on how you would like to expose your options.

### First Scenario

If all options are available everywhere, then create a single, monolithic `co::options_group` and provide it to each complete parsing function along the way. In this use-case, an application sets reasonable defaults in a application-level config file, supplements or overrides those options in an per-user configuration file, further supplements or overrides those options from environmental variables, and finally supplements or overrides those options in the arguments to main. In this scenario, every option in the `co::options_group` can be independently added at each level and the `co::variable_map` is expected to be valid along each step of the way otherwise an error is raised. Finally there is a single formatted help that shows all options. For example:

```C++
// create the monolithic options_group
co::options_group grp{
  co::make_option(",a",co::value<std::string>(),
    "Description of the 'a' option"),
  co::make_option(",b",co::value<std::string>(),
    "Description of the 'b' option"),
  co::make_option(",c",co::value<std::string>(),
    "Description of the 'c' option"),
  co::make_option("pi",co::value<double>(),
    "Value of Pi"),
  co::make_option("path",co::value<std::string>(),
    "Description of the path option"),
  co::make_option("foo",co::value<std::string>().implicit("bar"),
    "Description of the foo option")
};

/*
  parse from say, a app-wide config file assume it contains
  -a "a app value" -b "b app value"
*/
co::variable_map vm = parse_arguments(...,grp);

/*
  parse from say, a user config file assume it contains
 -b "b usr value" -c "c usr value"
*/
vm = parse_arguments(...,grp,vm);

/*
  parse from say, environmental variables and add
  to the variable map. Look for PI and PATH and
  convert to --pi and --path
*/
vm = parse_arguments(..., grp,vm);

/*
  Finally parse main's arguments
*/
co::variable_map final_vm = parse_arguments(...,grp,vm);
```

Source for this example can be found under [examples/scenario1.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/scenario1.cc)

Building and running yields:

```Shell
> ./scenario1
VM contains:
a -> a app value
b -> b app value
b -> b usr value
c -> c usr value
path -> /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin

> PI=3.14 ./scenario1
VM contains:
a -> a app value
b -> a app value
b -> b usr value
c -> c usr value
path -> /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
pi -> 3.14
```

### Second Scenario

In the second scenario, the `co::variable_map` must be in a valid state along the way but it is considered incomplete until main's arguments are included. This is actually a fairly common scenario. Suppose the first scenario use-case still applies and each of two configuration files and the environmental variables need to be examined before the command line arguments. Supplement this with the requirement that an option or operand must be given on the command line for the `co::variable_map` to be complete and valid. In this instance, the `co::options_group` need to be created for all options parsed from the config files and environmental variables and then supplemented with the necessary options and operands for the final parsing of main's arguments. For example:

```C++
/*
  create the initial options_group without required
  operands
*/
co::options_group grp{
  co::make_option(",a",co::value<std::string>(),
    "Description of the 'a' option"),
  co::make_option(",b",co::value<std::string>(),
    "Description of the 'b' option"),
  co::make_option(",c",co::value<std::string>(),
    "Description of the 'c' option"),
  co::make_option("pi",co::value<double>(),
    "Value of Pi"),
  co::make_option("path",co::value<std::string>(),
    "Description of the path option"),
  co::make_option("foo",co::value<std::string>().implicit("bar"),
    "Description of the foo option")
};

/*
  parse from say, a app-wide config file assume it contains
  -a "a app value" -b "b app value"
*/
co::variable_map vm = parse_arguments(...,grp);

/*
  parse from say, a user config file assume it contains
  -b "b usr value" -c "c usr value"
*/
vm = parse_arguments(...,grp,vm);

/*
  parse from say, environmental variables and add
  to the variable map. Look for PI and PATH and
  convert to --pi and --path
*/
vm = parse_arguments(..., grp,vm);

/*
  Finally supplement with the required operands and
  parse main's arguments
*/
grp.emplace_back(co::make_operand("operand",
  co::value<std::string>(),co::constrain().occurrences(1)));

co::variable_map final_vm = parse_arguments(...,grp,vm);
```

Source for this example can be found under [examples/scenario2.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/scenario2.cc)

Building and running yields:

```Shell
> ./scenario2
libc++abi.dylib: terminating with uncaught exception of type cmd_options::occurrence_error: occurrence_error
Abort trap: 6

> ./scenario2 input
VM contains:
a -> a app value
b -> b app value
b -> b usr value
c -> c usr value
operand -> input
path -> /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

### Third Scenario

In the third scenario, the interim `co::variable_map` is allowed to be in an invalid state. This is typical in cases where there are "hidden" options or options that may or may not be incrementally provided but must be available for the final `co::variable_map` to be complete and valid. Suppose the first scenario use-case still applies and each of two configuration files and the environmental variables need to be examined before the command line arguments. In this scenario however, there are options that are only allowed in the application-wide configuration file. These options must be present for the `co::variable_map` to be valid but they should not be available when parsing the later arguments. Additionally, they should not participate in the formatted output, i.e. the help output. User-visible options are also required for the `co::variable_map` to be valid but they are allowed to be provided either as an user-defined configuration file, in environmental variables, or on the command line. These options are all present in the formatted output.

The important thing to remember here is that `parse_arguments` examines the constraints on the `co::options_group` that it is given. So if each incremental parse receives its own `co::options_group`, the final complete parse needs to be given the union of all `co::options_group` to correctly apply all the individual constraints.

```C++
/*
  Application-wide, hidden options. These must be present
*/
co::options_group app_config_grp{
  co::make_option("app-config-a",co::value<std::string>(),
    "Description of the 'app-config-a' option",
    co::constrain().occurrences(1)),
  co::make_option("app-config-b",co::value<std::string>(),
    "Description of the 'app-config-b' option",
    co::constrain().occurrences(1))
};

/*
  User configuration options. 'foo', 'bar', and 'baz' must be present
  for vm to be valid.
*/
co::options_group usr_config_grp{
  co::make_option("foo,f",co::value<std::string>(),
    "Description of the 'foo' option",
    co::constrain().occurrences(1)),
  co::make_option("bar,b",co::value<std::string>(),
    "Description of the 'bar' option",
    co::constrain().occurrences(1)),
  co::make_option("path",co::value<std::string>(),
    "Set the user's PATH",
    co::constrain().occurrences(1)),
  co::make_option("pi",co::value<double>(),
    "Set the value of PI",
    co::constrain().occurrences(1)),
  co::make_operand("operand",co::value<std::string>(),
    co::constrain().occurrences(1))
};

/*
  Parse user configuration arguments, returned vm is NOT checked
  for constraints violations because any required arguments could
  be provided in environmental variables or on the command line.
  Specifically, only 'foo' and 'bar' are set here
*/
vm = co::parse_incremental_arguments(...,usr_config_grp,vm);

/*
  parse from say, environmental variables and add
  to the variable map. Look for PI and PATH and
  convert to --pi and --path
*/
vm = parse_arguments(...,usr_config_grp,vm);

/*
  Parse the command-line arguments, at this point, any missing options
  or operands are considered an error so check against the
  constraints. The returned variable_map is valid
*/
vm = co::parse_arguments(argv+1,argv+argc,usr_config_grp,vm);
```

Source for this example can be found under [examples/scenario3.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/scenario3.cc)

Building and running yields:

```Shell
> ./scenario3
libc++abi.dylib: terminating with uncaught exception of type cmd_options::occurrence_error: occurrence_error
Abort trap: 6

> PI=3.14 ./scenario3 operand
VM contains:
app-config-a -> configure a value
app-config-b -> configure b value
bar -> bar value
foo -> foo value
operand -> operand
path -> /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
pi -> 3.14

> ./scenario3 operand --pi=3.14
VM contains:
app-config-a -> configure a value
app-config-b -> configure b value
bar -> bar value
foo -> foo value
operand -> operand
path -> /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
pi -> 3.14
```

[Previous: Defining options](Defining-Operands) | [Next: Custom Type Support](Custom-Type-Support)