Operand creation using the EZ Interface is analogous to defining options in that it uses a free function with the following general form:

`make_operand(mapped_key,[value],[constraints]);`

Where:

* **mapped_key** The mapped_key is the key string to be used in the resulting `co::variable_map` after parsing. It must be present but can be any value including the mapped_key given in some other `make_operand`.

   For example:

   ```C++
   // make an operand with the my_operand_key
   co::options_group grp{
     make_operand("my_operand_key",...)
   };

   // assume parsing sees 2 operands
   co::variable_map vm = parse_arguments(grp,...);

   // num equals 2
   std::size_t num = vm.count("my_operand_key");
   ```

* **value** If given, it is an instance of type `co::value<T>` where `T` is the type that the argument string should be converted to. Support for all fundamental types is included including strings. After converting the string into the given type, it is stored as the `mapped_type` in the resulting `co::variable_map` embedded in an instance of `co::any`. The `co::value` interface is:

   ```C++
   template<typename T>
   struct value {
     typedef T value_type;

     value<T> & implicit(const T &val);
   };
   ```

   Although the `value` parameter is optional it is mostly for completeness as if `value` is missing then the argument string associated with the operands is discarded. In this case, the mapped value in the resulting `co::variable_map` is a default-constructed `co::any`. This could be useful if you just want to know the number of operands an not actually do anything with the given string.

   If `value` is provided and an implicit value is set, no conversion from the argument string to the type `T` will be attempted. In this case, the value stored in the mapped `co::any` is the specified implicit value.

   For example:

   ```C++
   co::options_group grp1{
     co::make_operand("my_key",...);
   };

   co::options_group grp2{
     co:: make_operand("my_key",co::value<int>());
   };

   co::options_group grp3{
     co:: make_operand("my_key",co::value<int>().implicit(42));
   };
 
   co::variable_map vm;

   // discard the given argument string and just store default constructed `co::any` objects.
   vm = co::parse_arguments(grp1,...);

   // attempt to convert the argument string to an integer throwing an error if conversion fails
   vm = co::parse_arguments(grp2,...);

   // discard the given argument string and always store the integer 42 in vm
   vm = co::parse_arguments(grp3,...);
   ```
