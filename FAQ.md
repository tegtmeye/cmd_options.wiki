## Why don't operands participate in formatted output?

The short answer is that there is no way to provide correct behavior for anything other than ASCII output. This limitation only effects the EZ Interface however.

For those that only care about ASCII output, they may not care about this limitation. The problem is that providing this capability in an interface that is consistent with the library _prohibits_ use with any non-ASCII output. As this only effects the EZ Interface and that interface is intended to mimic POSIX and GNU best-practices, this is not typically a limitation for most use-cases. For example, providing the `help` flag in most utilities looks something similar to that provided by the `bc` command:

```
> bc -h
usage: bc [options] [file ...]
  -h  --help         print this usage and exit
  -i  --interactive  force interactive mode
  -l  --mathlib      use the predefine math routnes
  -q  --quiet        don't print initial banner
  -s  --standard     non-standard bc constructs are errors
  -w  --warn         warn about non-standard bc constructs
  -v  --version      print version information and exit
```

Notice that the operands are not given in the two-column formatted help. This is not always the case but it is missing more often than not. If an explanation for each operand is needed, it is typically included in paragraph form before or after the two-column option output.

From an implementation standpoint, as the EZ Interface conforms to POSIX, all options must be from the portable character set (ASCII). Since the `mapped_key` in `make_option` is what is formatted, it should also be from the portable character set. This actually makes life easier as managing `co::variable_map` keys with non-ASCII characters can be error prone. The issue is that the `mapped_key` in `make_operand` _should't_ only be from the ASCII character set in internationally-aware applications.

So in summary, option _short names_ are ASCII but for a formatted operand to be meaningful, the _short name_ should be localized.
