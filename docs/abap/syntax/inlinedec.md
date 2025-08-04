# Inline Declarations

Allows developers to declare variables directly at the point of usage rather than at the beginning of a method or program.

```abap
DATA(var_name) = expression.
```

`var_name` is the name of the variable.

`expression` can be a literal, function call, method result, or another variable.

For example, before this feature, ABAP declarations could only be:

```abap
DATA: lv_count TYPE i,
      lv_name  TYPE string,
      lt_items TYPE STANDARD TABLE OF t_item.

lv_count = 10.
lv_name = 'John'.
lt_items = get_items( ).
```

Now you can do:

```abap
DATA(lv_count) = 10.
DATA(lv_name) = 'John'.
DATA(lt_items) = get_items( ).
```

You can also specify the type explicitly:

```abap
DATA(lv_amount TYPE p DECIMALS 2) = '123.45'.
```

# Source

- [Inline Declarations - ABAP Keyword Documentation](https://help.sap.com/doc/abapdocu_cp_index_htm/CLOUD/en-US/ABENINLINE_DECLARATIONS.html)