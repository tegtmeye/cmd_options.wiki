There are two types of argument parsing: complete and incremental. Complete argument parsing simply parses the given argument sequence given an `co::options_group` and returns a new `co::variable_map` with the results. Incremental parsing defers constraint checking provided in the `co::options_group` returning a new, possibly constraints-violating `co::variable_map`. This is useful for parsing arguments from multiple places but only checking for final correctness at the end. 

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

In each case, the returned `co::variable_map` will be checked for compliance against all constraints defined in the given `co::options_group`. Providing a starting `co::variable_map` is used to finalize constraints compliance after incrementally parsing.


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

## Multiple Incremental Parsing

Arguments can be incrementally or completely parsed any number of times in any order specific to your needs. For example, incrementally parsing options from a configuration file, then environmental variables, and finally completely parsing the main function. This can be done two ways depending on how you would like to expose your options.

### First Scenario

If all options are available everywhere, then create a single, monolithic `co::options_group` and provide it to each incremental and final parsing function along the way. In this use-case, an application sets reasonable defaults in a application-level config file, supplements or overrides those options in an per-user configuration file, further supplements or overrides those options from environmental variables, and finally supplements or overrides those options in the arguments to main. In this scenario, every option in the `co::options_group` can be independently added at each level and the `co::variable_map` is expected to be valid along each step of the way otherwise an error is raised. Finally there is a single formatted help that shows all options. For example:

```
// create the monolithic options_group
co::options_group grp{...};

// parse from say, a config file
co::variable_map vm = parse_options(...,grp);

// parse from say, environmental variables and add
// to the variable map
vm = parse_options(..., grp,vm);

// Finally parse main's arguments
co::variable_map final_vm = parse_options(...,grp,vm);
```

### Second Scenario

In the second scenario, the `co::variable_map` is allowed to be in an invalid state temporarily. This is actually a fairly common scenario. Suppose the first scenario use-case still applies and each of two configuration files and the environmental variables need to be examined before the command line arguments. Supplement this with the requirement that an operand must be given on the command line for the `co::variable_map` to be valid. In this instance, the `co::options_group` need to be created for all options parsed from the config files and environmental variables and used to parse each of these and then supplemented with the necessary operands for the final parsing of main's arguments. For example:

```
// create the initial options_group without required
// operands
co::options_group grp{...};

// parse from say, a config file
co::variable_map vm = parse_options(...,grp);

// parse from say, environmental variables and add
// to the variable map
vm = parse_options(..., grp,vm);

// Finally supplement with the required operands and 
// parse main's arguments
grr.push_back(...);
co::variable_map final_vm = parse_options(...,grp,vm);
```


### Third Scenario

The only important thing to remember is that `parse_arguments` examines the constraints on the `co::options_group` that it is given. So if each incremental parse receives its own `co::options_group`, the final complete parse needs to be given the union of all `co::options_group` to correctly apply all the individual constraints. For example:

```
// incrementally parse from say, a config file
co::options_group config_grp{...};
co::variable_map vm = parse_incremental_options(..., config_grp);

// incrementally parse from say, environmental variables and add
// to the variable map
co::options_group env_grp{...};
vm = parse_incremental_options(..., env_grp,vm);

// This ONLY checks the new variable_map against main_grp's constraints
co::options_group main_grp{...};
co::variable_map final_vm = parse_options(...,main_grp,vm);

// To check ALL constraints, ensure main_grp contains both 
// config_grp, and env_grp
co::options_group main_grp{...};
main_grp.append(config_grp.begin(),config_grp.end());
main_grp.append(env_grp.begin(),env_grp.end());
co::variable_map final_vm = parse_options(...,main_grp,vm);

```

## Example

The example below simulates parsing arguments from some other source (possibly from a configuration file) and then the `main` function with GNU-extended processing style. This example source can be found under [examples/parsing.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/parsing.cc)


```C++
int main (int argc, char *argv[])
{
  namespace co = cmd_options;

  co::options_group grp{
    // accepts --bar and -b without an argument
    co::make_option("bar,b","Description of the bar flag"),

    // accepts --foo <arg> or -f <arg> The mapped value is a string
    co::make_option("foo,f",co::value<std::string>(),
      "Description of option that requires a string argument",
      co::constrain().occurrences(1)),

    // accepts -z <arg> or -z The mapped value is a string with default
    // "implicit'
    co::make_option(",z",co::value<std::string>().implicit("implicit"),
      "Description of the 'z' option that takes an optional string"),

    // accepts an operand in any position. The mapped value is a string
    co::make_operand("operand_key",co::value<std::string>())
  };


  /*
    Assume conf was created from some other source, a configuration file
    for example.
  */
  std::vector<std::string> conf{
    "--bar"
  };

  /*
    The there should be exactly 1 'foo' option in a valid variable_map
    instance but since the parse was incremental, there is no error.
  */
  co::variable_map vm = co::parse_incremental_arguments(conf.begin(),
    conf.end(),grp);


  /*
    parse the main arguments and put into the variable map. Don't forget
    that the first argument (argv[0]) is the program name! Since this is
    a full parse, there will be an error if 'foo' has not been given.
  */
  vm = co::parse_arguments(argv+1,argv+argc,grp,vm);

  for(auto &key_val : vm) {
    std::cout << "key: " << key_val.first;
    if(!co::is_empty(key_val.second))
      std::cout << " value: " << co::any_cast<std::string>(key_val.second);
    std::cout << "\n";
  }

  return 0;
}
```

Compiling and then running without providing the `--foo` option yields an error but only at the point main's arguments are parsed.

```
> ./parsing 
libc++abi.dylib: terminating with uncaught exception of type cmd_options::occurrence_error: occurrence_error
Abort trap: 6


> ./parsing --bar -z operand
libc++abi.dylib: terminating with uncaught exception of type cmd_options::occurrence_error: occurrence_error
Abort trap: 6

> ./parsing --foo arg
key: bar
key: foo value: arg
```