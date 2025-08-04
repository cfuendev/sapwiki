# Selection Screen Control

There are many ways in which we can dynamically control the selection screen of an ABAP report 

## Looping

Everytime you wish to change a parameter in a selection screen, you must loop through all of them via a `LOOP AT SCREEN` statement

```
LOOP AT SCREEN.
    IF screen-name EQ '<Paramer_Name>'.
        " Here goes Screen Control code
        MODIFY SCREEN.
    ENDIF.
ENDLOOP.
```

## Disabling Parameter Input

```
SCREEN-INPUT = '0'
```

## Disabling Parameter Search Help (Match Code)

```
SCREEN-VALUE_HELP = '0'
```

# Sources
- [Enable or disable "Possible Entries" matchcode property in GUI Dynpro with ABAP code](https://community.sap.com/t5/application-development-and-automation-discussions/enable-or-disable-quot-possible-entries-quot-matchcode-property-in-gui/m-p/10991400)