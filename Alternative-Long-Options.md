There are at least two additional style of long options--typically used in compilers; `-<char>[no-]opt` and `-<char>[opt]`. For example:

```Shell
> -ffoo          # key: 'foo', value: 'true', --foo is invalid
> -fno-foo       # key: 'foo', value: 'false', --foo is invalid
> -ffoo=bar      # key: 'foo', value: 'bar', --foo is invalid
> -MT target     # key: 'MT', value: 'target', -MT=target is invalid 
```

Handling these types of options generally distills down to the following: 

1. Writing a custom _unpack function_ that determines if the `<char>` is seen
1. Return an `option_pack` containing the extracted key and packed value if appropriate.

In the Boost **program_options** `custom_syntax` [example](Boost-Custom-Syntax), `-f[no]-opt` unpacked to a value of `true` or `false` depending on whether or not the `no-` prefix was seen. There are a number of ways to accomplish this depending on the application.

This is strictly not necessary and in fact, complicates things because a packed value requires a custom help formatter for that options to prevent it explicitly implying that it takes an unpacked argument. That is, `-ffoo true` is invalid for GCC-style `-f` long options. In **cmd_options**, for options that do not take arguments, the parser checks to see if an implicit value was provided. If so, it is used to populate the `variable_map` value otherwise the value is a default-constructed `co::any` object which indicates that the options was encountered. Setting an implicit value for options that do not take arguments is not possible in the EZ Interface but the solution is straightforward and can can be easily wrapped in a convenience function. For example:


```C++

```