# Data Declarations (TYPE, LIKE, TABLE, RANGE)

Understanding ABAP's declaration syntax is crucial for avoiding runtime errors and writing efficient code. This is a comprehensive breakdown of all declaration types with usage examples:

## 1. Basic Declarations
```abap
" Predefined types
DATA: lv_int    TYPE i,           " Integer (4-byte)
      lv_char   TYPE c LENGTH 10,  " Character string
      lv_string TYPE string,       " Dynamic string
      lv_date   TYPE d,            " Date
      lv_time   TYPE t,            " Time
      lv_packed TYPE p DECIMALS 2, " Packed number
      lv_xstring TYPE xstring.     " Binary data

" DDIC-based types
DATA: lv_matnr TYPE matnr,         " Material number from DDIC
      lv_bukrs TYPE bukrs.         " Company code
```

## 2. Structure Declarations
```abap
" Local structure type
TYPES: BEGIN OF ty_person,
         id    TYPE i,
         name  TYPE string,
         email TYPE string,
       END OF ty_person.

" Structure instance
DATA: ls_person TYPE ty_person.

" DDIC structure
DATA: ls_mara TYPE mara.  " Standard material structure
```

## 3. Table Declarations
```abap
" Standard table (most common)
DATA: lt_std_tab TYPE STANDARD TABLE OF ty_person.

" Sorted table (unique key)
DATA: lt_sorted_tab TYPE SORTED TABLE OF ty_person 
      WITH UNIQUE KEY id.

" Hashed table (optimized for key access)
DATA: lt_hashed_tab TYPE HASHED TABLE OF ty_person 
      WITH UNIQUE KEY id.

" Index table (legacy - avoid)
DATA: lt_index_tab TYPE INDEX TABLE OF ty_person.

" With header line (legacy - avoid)
DATA: lt_old_tab TYPE TABLE OF ty_person WITH HEADER LINE.
```

## 4. RANGE Tables (For WHERE clauses)
```abap
" Traditional declaration
DATA: lr_matnr TYPE RANGE OF matnr,
      ls_matnr LIKE LINE OF lr_matnr.

ls_matnr-sign   = 'I'.    " Include
ls_matnr-option = 'EQ'.   " Equal
ls_matnr-low    = '100-100'.
APPEND ls_matnr TO lr_matnr.

" Modern VALUE syntax
DATA(lr_bukrs) = VALUE RANGE OF bukrs(
  ( sign = 'I' option = 'BT' low = '1000' high = '2000' )
).
```

## 5. Reference Variables
```abap
" Data reference
DATA: lref_data TYPE REF TO data.
CREATE DATA lref_data TYPE matnr.

" Object reference
DATA: lo_obj TYPE REF TO zcl_material.
CREATE OBJECT lo_obj.
```

## 6. Constants
```abap
CONSTANTS: lc_max_items TYPE i VALUE 100,
           lc_pi        TYPE p DECIMALS 5 VALUE '3.14159'.
```

## 7. Inline Declarations (ABAP 7.40+)
```abap
" Variable declaration
DATA(lv_counter) = 0.

" Structure declaration
DATA(ls_material) = VALUE mara( matnr = '100-100' ).

" Table declaration
DATA(lt_materials) = VALUE ty_person_table( ( id = 1 name = 'John' ) ).

" SQL context
SELECT * FROM mara INTO TABLE @DATA(lt_mara).
```

## 8. Field Symbols
```abap
" Declaration
FIELD-SYMBOLS: <fs_struc> TYPE any,
               <fs_table> TYPE ANY TABLE.

" Assignment
ASSIGN ls_mara TO <fs_struc>.
ASSIGN lt_mara TO <fs_table>.

" Inline declaration
LOOP AT lt_materials ASSIGNING FIELD-SYMBOL(<fs_line>).
  <fs_line>-name = 'New Name'.
ENDLOOP.
```

## 9. Special Types
```abap
" Numeric types
DATA: lv_decfloat TYPE decfloat16,  " High-precision float
      lv_curr     TYPE curr,        " Currency amount
      lv_quan     TYPE quan.        " Quantity

" Date/time extensions
DATA: lv_timestamp TYPE timestamp,  " UTC timestamp
      lv_timestampl TYPE timestampl. " Long timestamp

" Special strings
DATA: lv_numc     TYPE n LENGTH 10, " Numeric string
      lv_raw      TYPE x LENGTH 16. " Raw byte data
```

## 10. Common Mistakes & Fixes

| Error Case | Correct Syntax | Why |
|------------|----------------|-----|
| `DATA lt_table TYPE TABLE` | `DATA lt_table TYPE TABLE OF mara` | Missing row type |
| `DATA ls_struc TYPE mara WITH HEADER LINE` | `DATA ls_struc TYPE mara` | Obsolete syntax |
| `DATA(lt_table) = lt_source[]` | `DATA(lt_table) = lt_source` | Unnecessary [] |
| `READ TABLE lt_tab INTO DATA(ls) INDEX 1` | `READ TABLE lt_tab INDEX 1 INTO DATA(ls)` | Syntax position |
| `SELECT * FROM mara INTO lt_mara` | `SELECT * FROM mara INTO TABLE @lt_mara` | Missing @ for host var |

---

## Cheat Sheet: Declaration Patterns

1. **Simple Variables**:  
   `DATA lv_var TYPE dtype [VALUE val]`

2. **Internal Tables**:  
   `DATA lt_tab TYPE TABLE OF dtype [WITH KEY]`

3. **Ranges for WHERE clauses**:  
   `DATA lr_field TYPE RANGE OF dtype`

4. **Dynamic Data Handling**:  
   `FIELD-SYMBOLS: <fs> TYPE any`  
   `DATA lref TYPE REF TO data`

5. **Modern ABAP**:  
   Prefer inline `DATA(...)` over explicit declarations

6. **Type Safety**:  
   Always specify full type (`TYPE matnr`) rather than generic (`TYPE char10`)