First and foremost, the EZ Interface is a simple wrapper around the [Advanced Interface](Advanced-Interface) so any feature that you like or dislike can be modified as necessary to achieve your goals. The interface is broken down into several parts:

1. **_Option and operand creation:_** Each of the supported types of options and operands are created via a free function with reasonable defaults.

1. **_POSIX and GNU extended option handling:_** Each given option string can be parsed according to the full POSIX or GNU extended option syntax guidelines. That is, using the EZ Interface for option or operand creation will guarantee option syntax compliance according to these guidelines. There is no way to change this behavior within the EZ Interface but it is fairly trivial to inject your own syntax handling code using the [Advanced Interface](Advanced-Interface).

1. **_Option and operand formatting:_** Using the EZ Interface automatically outputs fully formatted help-style strings for all options built on fundamental types. If using your own type, simply overload `operator<<(std::stream &out, your_type)` to gain support. If can't or don't want to overload `operator<<`, another mechanism exists. Formatting provides basic, but not full, unicode support as well. See [Unicode Support](Unicode-Support) for more information.

All code lives in the namespace `cmd_options`. Here it is abbreviated to `co`. That is: 

```C++
namespace co = cmd_options;
```

The general sequence of events are:

1. Specify one or more option and operands in `co::option_description` objects and place them into a `std::vector<co::option_description>` (typedef'ed as a `co::options_group`). See [Creating Options and Operands](#creating-options-and-operands).
1. Provide the `co::options_group` and the given arguments to be parsed to the parse function `co::parse_arguments`. The return value is a `std::multimap<std::string,co::any>` (typedef'ed as `co::variable_map`).
2. Query the `co::variable_map` to determine what was parsed. The keys of the `co::variable_map` are the option names or the provided key string for operands. The mapped values are `co::any` objects (which is typedef'ed to `boost::any` or `std::any` depending if you are compiling with C++17) holding the value of the option or operand or a default-constructed `co::any` if the argument was optional.

## Creating Options and Operands

An option or operand description is simply an properly-outfitted `option_description` structure. You can create a default `option_description` and use it to parse command arguments but it will not do anything. That is, it will not participate in the parsing. You can create any number of options or operands but there are no checks to ensure they do not conflict. Option descriptions are evaluated in-order before operand descriptions so make sure that one does not override or hide another unless that is what you want. For example:

```C++
co::option_description desc1 = ... // assume looks for --foo integer_arg
co::option_description desc2 = ... // assume looks for --foo string_arg
```

If `desc1` appears before `desc2` in the options group given to the parse function, argument conversion to an integer will _always_ be attempted, possibly throwing an error if the conversion fails.

The EZ Interface uses free-functions to create an `option_description` with the required functionality based on the function's arguments. Each option can also be _hidden_. That is, it will fully participate in the parsing of the arguments but it will not be visible in any formatted output. Operands are always hidden in formatted output. See the [[FAQ | FAQ#why-doesnt-operands-participate-in-formatted-output ]] for why this is the case.

## Parsing Arguments

Parsing Arguments is the same for both the EZ Interface and the Advanced Interface. Simply supply a properly specified `co::options_group` to either the `co::parse_incremental_arguments` or the `parse_arguments` function optionally along with an existing `co::variable_map` and the _end-of-options_ identifier. See [Parsing Arguments](Parsing-Arguments) for more information.

[Previous: Introduction](Introduction) | [Next: Defining Options](Defining-EZ-Interface-Options)