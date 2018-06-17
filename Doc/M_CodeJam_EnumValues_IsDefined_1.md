# EnumValues.IsDefined Method (String, Boolean)
 

Determines whether the specified enum name is defined.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public bool IsDefined(
	string name,
	bool ignoreCase
)
```

**VB**<br />
``` VB
Public Function IsDefined ( 
	name As String,
	ignoreCase As Boolean
) As Boolean
```

**F#**<br />
``` F#
member IsDefined : 
        name : string * 
        ignoreCase : bool -> bool 

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name to check.</dd><dt>ignoreCase</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` the casing will be ignored.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the specified enum name is defined; otherwise, `false`.

## See Also


#### Reference
<a href="T_CodeJam_EnumValues">EnumValues Class</a><br /><a href="Overload_CodeJam_EnumValues_IsDefined">IsDefined Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />