There are at least two additional style of long options--typically used in compilers; `-<char>[no-]opt` and `-<char>[opt]`. For example:

```Shell
> -ffoo          # key: 'foo', value: 'true', --foo is invalid
> -fno-foo       # key: 'foo', value: 'false', --foo is invalid
> -ffoo=bar      # key: 'foo', value: 'bar', --foo is invalid
> -MT target     # key: 'MT', value: 'target', -MT=target is invalid 
```
