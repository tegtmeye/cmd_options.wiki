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

There are a number of ways to accomplish this depending on the application and whether or not you wish to use the EZ Interface help formatter.

In the Boost **program_options** `custom_syntax` [example](Boost-Custom-Syntax), `-f[no]-opt` unpacks to a value of `true` or `false` depending on whether or not the `no-` prefix was seen. Unfortunately, in both this version and the Boost **program_options** version that it mimics, misrepresents acceptable 'foo' syntax in the help message. This is because there is no way in **program_options** to modify the formatted help string. 

```C++
> ./co_custom_syntax --help
  --help                  produce help message
  --foo <arg>             just an option
  -fno-bar                just an option

In addition -ffoo and -fno-foo syntax are recognized.
```
In **cmd_options**, a custom `key_description` can be provided that will be used with the EZ Interface formatter to display the correct help message as in the `-fno-bar` example above.

Custom option syntax is provided in the "cmd_options" subdirectory.


1. [-f[no]-opt style syntax](f_flag.h)