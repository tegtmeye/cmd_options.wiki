```C++
#include <cmd_options/f_flag.h>
```

This provides `-<char>[no-]opt` and `-<char>[opt]` option parsing often seen in GNU applications. There are convenience functions that configure the option appropriately to include the underlying value type, whether the value is default negative, and setting constraints. It has the following general form:

`make_f_flag<value_type>(opt_spec,[ext_desc],[negative_form],[constraints]);`

A hidden version, or one that gets ignored by the EZ Interface formatter, is also available with the general form:

`make_hidden_f_flag<value_type>(opt_spec,[constraints]);`

## value_type

The `value_type` template argument sets the underlying value type stored in the `variable_map`. Setting or disabling this flag results in unpacked string value of a '1' or a '0' and therefore the provided `value_type` must be convertible from one of these string values. Built in support in any of the fundamental numeric types, characters, and strings. See [custom type support](EZ-Interface-Custom-Type-Support) for more information on how to convert values to user-defined types.

## opt_spec

A character string of the form: `long_opt,mapped_key`. Meaning, accept `--long_opt` and access it in the resulting `co::variable_map` by `mapped_key`. The `long_opt` specifier can be a sequence of any length.

For example

```C++
co::options_group grp{
  co::make_f_flag("foo,foo-key",...)
}
```

Valid syntax for parsing is `-ffoo` or `-fno-foo` and the resulting value is accessible in the `variable_map` via `foo-key`.

## ext_desc

If given, then `ext_desc` is simply a string containing a human-readable description of what the option does. This string is only used during formatted conversion to a help string. The [default formatter](EZ-Interface-Help-Formatting#default-formatter) includes a simple substitution engine that will replace certain sequences with the human-readable descriptions of various option aspects. These are not set however as they don't make sense in this context (see below).

See [Unicode Support](Unicode-Support) for how to use this string with local dialects.

## negative_form

For many GNU-style applications using a `-f[no]-opt` style flag, if a particular option is positive by default, the negative form will be displayed in the help. The reverse is true for options that are negative by default. For example, suppose the `foo` option is positive by default and the `bar` option is negative by default, the help message could show:

```sh
> example --help
  --help,-h               produce help message
  -ffoo                   enable foo (default disabled)
  -fno-bar                disable bar (default enabled)

```

This flag sets whether or not the help message prepends `no` to the option. For example, `-fno-foo` otherwise the help message will display `-ffoo`.

## constraints

If provided, an instance of `co::constrain` that evaluates the resulting `co::variable_map` for number of occurrences, argument position, and mutual inclusion/exclusion throwing an error if violated. Use of `co::constrain` is exactly the same as normal options. See [EZ Interface Options](Defining-EZ-Interface-Options#constraints) for a full description.
