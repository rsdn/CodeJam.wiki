# MappingSchema.ChangeType Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an object of a specified type whose value is equivalent to a specified object.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Object ChangeType(
	Object value,
	Type conversionType
)
```

**VB**<br />
``` VB
Public Function ChangeType ( 
	value As Object,
	conversionType As Type
) As Object
```

**F#**<br />
``` F#
member ChangeType : 
        value : Object * 
        conversionType : Type -> Object 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An object to convert.</dd><dt>conversionType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type of object to return.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />An object whose type is <i>conversionType</i> and whose value is equivalent to <i>value</i>.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />