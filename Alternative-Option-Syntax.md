There are many examples of non-standard option syntax in use. The library includes several implementations in separate header files that can be directly used in your executable or modified to suit your needs. If you implement a particular syntax that is not included with the library, please consider contributing it via a pull request.

If the `cmd_options` library was installed using GNU Autotools, a subdirectory was also created in the install location named "cmd_options". The various alternative options syntax can be directly included.

```bash
> ls $PREFIX/include
cmd_options.h
cmd_options/
> ls $PREFIX/include/cmd_options
f_flag.h
...
```

In your code:

```C++
#include <cmd_options.h>
#include <cmd_options/f_flag.h>
```