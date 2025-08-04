# Host Variables @( )

Host variables in ABAP allow you to embed ABAP variables directly in SQL statements (Native SQL, ADBC, AMDP). The @( ) syntax is used to reference ABAP variables in these contexts.

Since ABAP 7.40+, inline declarations (DATA(...)) can be used with host variables

```abap
" Classic host variable (pre-7.40)
DATA lv_matnr TYPE matnr VALUE '100-100'.
SELECT SINGLE matnr FROM mara INTO @lv_matnr WHERE matnr = @lv_matnr.

" Inline declaration (7.40+)
SELECT SINGLE matnr FROM mara INTO @DATA(lv_result) WHERE matnr = @( '100-100' ).
```

`@lv_matnr` → Classic host variable.
`@( expression )` → Inline host variable (supports expressions).
`@DATA(...)` → Inline declaration inside SQL.

## Inline Expressions

The `@( )` syntax used by Host Variables allows inline expressions inside SQL statements.

```abap
" Using a direct value
SELECT matnr FROM mara INTO TABLE @DATA(lt_materials) 
  WHERE matnr = @( '100-100' ).

" Using an expression
SELECT matnr FROM mara INTO TABLE @DATA(lt_materials)
  WHERE erdat = @( sy-datum - 30 ). " Last 30 days

" Using a method call
SELECT matnr FROM mara INTO TABLE @DATA(lt_materials)
  WHERE matnr = @( get_material_number( ) ).
```

## Advanced Use Cases

Dynamic WHERE Clause with Host Variables

```abap
DATA(lv_condition) = `matnr = @( '100-100' ) AND werks = @( '1000' )`.
SELECT matnr FROM mara INTO TABLE @DATA(lt_data) WHERE (lv_condition).
```

Using Inline Declarations in LOOPs

```abap
LOOP AT lt_materials INTO DATA(ls_mat).
  SELECT SINGLE maktx FROM makt INTO @DATA(lv_maktx)
    WHERE matnr = @ls_mat-matnr AND spras = @sy-langu.
  WRITE: / ls_mat-matnr, lv_maktx.
ENDLOOP.
```