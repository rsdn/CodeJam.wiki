# EnumValues.GetByName Method (String, Boolean)
 

Tries to get enum field by its name.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public EnumValue GetByName(
	string name,
	bool ignoreCase
)
```

**VB**<br />
``` VB
Public Function GetByName ( 
	name As String,
	ignoreCase As Boolean
) As EnumValue
```

**F#**<br />
``` F#
member GetByName : 
        name : string * 
        ignoreCase : bool -> EnumValue 

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the enum field.</dd><dt>ignoreCase</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` the casing will be ignored.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_EnumValue">EnumValue</a><br />Enum field with matching name.

## See Also


#### Reference
<a href="T_CodeJam_EnumValues">EnumValues Class</a><br /><a href="Overload_CodeJam_EnumValues_GetByName">GetByName Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />