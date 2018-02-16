_"Make easy things easy and hard things possible..."_

The `cmd_options` library is a small library for parsing command options. Command options are traditionally what one would think of being passed to the the `main` function in `argv`--but it doesn't have to be. These typically represent values that are set or enabled/disabled as runtime configurations. The `cmd_options` library is designed for easy specification and handling of the `argv` array but it also can be used for general-purpose key/value specification handling. There are two APIs exposed in the library, the EZ interface and a low-level advanced interface. For most applications of parsing the `argv` array passed to main as runtime configuration, the EZ interface should cover all but the most uncommon use-cases. For advanced handling or cases with very non-standard syntax, the advanced interface can be used to parse most anything.

**A Word on Notation:**

For the purposes of this document, definitions and notation will follow that of POSIX's [_Utility Argument Syntax_](http://pubs.opengroup.org/onlinepubs/009695399/basedefs/xbd_chap12.html). For the following definitions, please reference the POSIX example:

```
utility_name -f -b arg operand
```

* **Option:** A string starting with option prefix, a single `-` in the case of POSIX, that may or may not take an argument. If an option does not take an argument, it is often referred to as a "flag". If it does take an argument, then it is sometimes referred to as an "option-argument". In the above example, the `-f` and `-b` are options.
* **Flag:** An option that strictly does not take an argument. Flags are typically used as boolean or inclusionary/exclusionary settings. For example, `-v` may mean "be verbose" in the output whereas not setting the options means "do not be verbose". Although some options may allow the argument to be optional, for the purposes of this document, optional arguments are defined as "option-arguments". In the above example, the `-f` would be considered a flag.
* **Option-argument:** An option that strictly or optionally takes an argument. In the above example, the `-b` with the argument `arg` are both considered as a single option-argument.
* **Operand:** Any string not considered an option.

For both interfaces, basic use comes down to the following steps:

1. Build an array of descriptors (`option_description`) where each describe a specific type of option or operand handling.
1. Provide the array of descriptors and an array of tokens to be evaluated to the parse function which returns a std::multimap of key-value pairs of the parsed tokens.

The [EZ Interface](EZ-Interface) provides the most common POSIX and GNU-style argument handling. That is, if you simply want to parse the `argv` array provided to `main` using standard POSIX or GNU long-option syntax, then the EZ interface will probably meet your needs. If you need non-standard syntax or custom handling, you can drop down into the [Advanced Interface](Advanced-Interface) as needed to supplement, customize, or completely replace the EZ interface.

## Design Philosophy