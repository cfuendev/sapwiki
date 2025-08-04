# ABAP RANGE Tables: Dynamic Filtering Powerhouse

## What is a RANGE Table?
A RANGE table is a **special internal table** used for dynamic `WHERE` conditions in ABAP. It allows you to:
- Pass multiple filter values to SQL statements
- Create complex filter conditions (`EQ`, `NE`, `BT`, `CP`, etc.)
- Build dynamic selection screens logic

```

## Structure of a RANGE Table
Every RANGE table has this fixed structure:
```abap
TYPES: BEGIN OF range_line,
         sign   TYPE c LENGTH 1,  " I (include) or E (exclude)
         option TYPE c LENGTH 2,  " Comparison operator
         low    TYPE data_type,   " Lower limit
         high   TYPE data_type,   " Upper limit
       END OF range_line.
```

## Declaration Methods

### 1. Direct TYPE RANGE OF
```abap
DATA: lr_gjahr TYPE RANGE OF gjahr,  " Fiscal year
      lr_bukrs TYPE RANGE OF bukrs.  " Company code
```

### 2. Using RANGE Table Type
```abap
TYPES: tr_matnr TYPE RANGE OF matnr.
DATA: lr_matnr TYPE tr_matnr.
```

### 3. Inline Declaration
```abap
DATA(lr_werks) = VALUE RANGE OF werks( ). " Plant
```

## Filling RANGE Tables

### Traditional Method (APPEND)
```abap
DATA: ls_range LIKE LINE OF lr_gjahr.

ls_range-sign   = 'I'.     " Include
ls_range-option = 'EQ'.    " Equal
ls_range-low    = '2023'.
APPEND ls_range TO lr_gjahr.

ls_range-option = 'BT'.    " Between
ls_range-low    = '2020'.
ls_range-high   = '2022'.
APPEND ls_range TO lr_gjahr.
```

### Modern VALUE Syntax (ABAP 7.40+)
```abap
lr_gjahr = VALUE #(
  ( sign = 'I' option = 'EQ' low = '2023' ) 
  ( sign = 'I' option = 'BT' low = '2020' high = '2022' )
  ( sign = 'E' option = 'EQ' low = '2024' ) " Exclude 2024
).
```

### With Calculations
```abap
DATA(gv_current_year) = sy-datum(4).

lr_gjahr = VALUE #( 
  ( sign = 'I' option = 'BT' 
    low  = '2020' 
    high = gv_current_year - 1 ) " Dynamic calculation
).
```

## Using RANGE Tables in SQL
```abap
SELECT * FROM bkpf
  WHERE gjahr IN @lr_gjahr   " MUST use @ for host variable
    AND bukrs IN @lr_bukrs
  INTO TABLE @DATA(lt_documents).
```

## Key Options (OPERATION)

| Option | Meaning       | Example                     |
|--------|---------------|-----------------------------|
| `EQ`   | Equal         | `WHERE field = 'X'`         |
| `NE`   | Not Equal     | `WHERE field <> 'X'`        |
| `GT`   | Greater Than  | `WHERE field > 100`         |
| `LT`   | Less Than     | `WHERE field < 100`         |
| `GE`   | Greater/Equal | `WHERE field >= 100`        |
| `LE`   | Less/Equal    | `WHERE field <= 100`        |
| `BT`   | Between       | `WHERE field BETWEEN 1-100` |
| `NB`   | Not Between   | `WHERE field NOT 1-100`     |
| `CP`   | Contains Pat. | `WHERE field LIKE '*ABC*'`  |
| `NP`   | No Pattern    | `WHERE field NOT LIKE '*X*'` |

## SIGN Values
| Sign | Meaning    | Behavior                  |
|```---|------------|---------------------------|
| `I`  | Include    | Adds to selection result  |
| `E`  | Exclude    | Removes from selection    |

```

## Common Use Cases

### 1. Dynmic WHERE Clauses
```abap
FORM get_data USING pr_bukrs TYPE RANGE OF bukrs
                   pr_gjahr TYPE RANGE OF gjahr.
  SELECT * FROM bkpf
    WHERE bukrs IN @pr_bukrs
      AND gjahr IN @pr_gjahr
    INTO TABLE @DATA(lt_data).
ENDFORM.
```

### 2. Selection Screen Parameters
```abap
SELECT-OPTIONS: s_matnr FOR mara-matnr. " Automatically creates RANGE table

SELECT * FROM mara
  WHERE matnr IN @s_matnr
  INTO TABLE @DATA(lt_materials).
```

### 3. Complex Filter Logic
```abap
lr_status = VALUE #( 
  ( sign = 'I' option = 'EQ' low = 'N' ) " New
  ( sign = 'I' option = 'EQ' low = 'P' ) " Processing
  ( sign = 'E' option = 'EQ' low = 'X' ) " Exclude Cancelled
).
```