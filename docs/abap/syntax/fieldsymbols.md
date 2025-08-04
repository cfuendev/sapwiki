# Field Symbols

Field symbols are pointers to data objects in ABAP (similar to dereferenced pointers in C). They allow dynamic access to variables without copying data.

```abap
" Basic declaration
FIELD-SYMBOLS: <fs_data> TYPE any.

" Assignment to variable
DATA(lv_number) = 42.
ASSIGN lv_number TO <fs_data>.

" Now <fs_data> points to lv_number
IF <fs_data> IS ASSIGNED.
    WRITE <fs_data>. " Output: 42
    UNASSIGN <fs_data>.
ENDIF.

```

`FIELD-SYMBOLS(<>)` → Declares a field symbol
`ASSIGN ... TO` → Links to a data object
`<fs_name>` → Used like a normal variable
`UNASSIGN <fs_data>.` → ALWAYS `UNASSIGN` after use to prevent dangling pointers
`IF <fs_data> IS ASSIGNED.` → ALWAYS Always check assignment success

## Basic Use Cases

**Type-Safe Assignment**
```abap
FIELD-SYMBOLS: <fs_matnr> TYPE matnr.
ASSIGN lv_matnr TO <fs_matnr> CASTING. " With type check
```

**Structure Component Access**
```abap
DATA: ls_mara TYPE mara.
FIELD-SYMBOLS: <fs_component> TYPE any.

ASSIGN COMPONENT 'MATNR' OF STRUCTURE ls_mara TO <fs_component>.
<fs_component> = '100-100'. " Modifies ls_mara-matnr
```

**Dynamic Table Operations**
```abap
FIELD-SYMBOLS: <fs_line> TYPE any,
               <fs_value> TYPE any.

LOOP AT lt_materials ASSIGNING <fs_line>.
  ASSIGN COMPONENT 'MATNR' OF STRUCTURE <fs_line> TO <fs_value>.
  WRITE <fs_value>.
ENDLOOP.
```

## Advanced Use Cases

**Dynamic Type Handling**
```abap
FIELD-SYMBOLS: <fs_structure> TYPE any,
               <fs_field> TYPE any.

CREATE DATA dref TYPE (lv_type_name).
ASSIGN dref->* TO <fs_structure>.

ASSIGN COMPONENT lv_field_name OF STRUCTURE <fs_structure> TO <fs_field>.
<fs_field> = lv_value.
```

**Performance Optimization**
```abap
" Avoids copying data during LOOP
FIELD-SYMBOLS: <fs_row> TYPE mara.

LOOP AT lt_huge_table ASSIGNING <fs_row>.
  <fs_row>-matnr = 'NEW_VALUE'. " Direct memory modification
ENDLOOP.
```

**Generic Programming**
```abap
FIELD-SYMBOLS: <fs_table> TYPE STANDARD TABLE.

ASSIGN lt_any_table TO <fs_table>. " Works with any table type
LOOP AT <fs_table> ASSIGNING FIELD-SYMBOL(<fs_line>).
  " Process unknown structures
ENDLOOP.
```