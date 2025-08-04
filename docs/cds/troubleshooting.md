# Troubleshooting

Shit can go wrong while making Views. Crazy, I know

## Reference Information Missing

While creating a new View, you can get the error..

`reference information missing or data type wrong`
[(SD_CDS_ENTITY, Message 086)](https://www.michaelmanagement.com/sap-error-messages/en/sd_cds_entity/sd_cds_entity086)

..Which points out that the CDS View didn't include the reference element needed for a CURR or QUAN datatype

**Fix**

1. Associate the foreign field that your original table uses as reference

You'll probably find it like an annotation in the original table
```
@Semantics.amount.currencyCode : 'bkpf.waers'
  valor_pago       : zfi_e_valor_pago;
```

In this case, the table wasw `bkpf` and the field was `waers`, so we associate 

```
association [0..1] to t001 as _Currency on $projection.bukrs = _Currency.bukrs
```

2. Create the reference element (CDS View field with the referenced field)
```
_Currency.waers as Waers,  // Critical: provides currency info
```

3. Then add the annotation to the faulty field.

```
@Semantics.amount.currencyCode : 'bkpf.waers'
  valor_pago       : zfi_e_valor_pago;
```