# MappingSchema.SetScalarType Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Sets an scalar type indicator scalar for provided type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void SetScalarType(
	Type type,
	bool isScalarType = true
)
```

**VB**<br />
``` VB
Public Sub SetScalarType ( 
	type As Type,
	Optional isScalarType As Boolean = true
)
```

**F#**<br />
``` F#
member SetScalarType : 
        type : Type * 
        ?isScalarType : bool 
(* Defaults:
        let _isScalarType = defaultArg isScalarType true
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to set.</dd><dt>isScalarType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Acalar type indicator.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />