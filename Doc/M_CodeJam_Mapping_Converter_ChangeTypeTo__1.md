# Converter.ChangeTypeTo(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an object of a specified type whose value is equivalent to a specified object.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T ChangeTypeTo<T>(
	Object value,
	MappingSchema mappingSchema = null
)

```

**VB**<br />
``` VB
Public Shared Function ChangeTypeTo(Of T) ( 
	value As Object,
	Optional mappingSchema As MappingSchema = Nothing
) As T
```

**F#**<br />
``` F#
static member ChangeTypeTo : 
        value : Object * 
        ?mappingSchema : MappingSchema 
(* Defaults:
        let _mappingSchema = defaultArg mappingSchema null
*)
-> 'T 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An object to convert.</dd><dt>mappingSchema (Optional)</dt><dd>Type: <a href="T_CodeJam_Mapping_MappingSchema">CodeJam.Mapping.MappingSchema</a><br />A mapping schema that defines custom converters.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of object to return.</dd></dl>

#### Return Value
Type: *T*<br />An object whose type is <i>conversionType</i> and whose value is equivalent to <i>value</i>.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_Converter">Converter Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />