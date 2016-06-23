# DefaultValue.GetValue Method (Type, MappingSchema)
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets default value for provided <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Object GetValue(
	Type type,
	MappingSchema mappingSchema = null
)
```

**VB**<br />
``` VB
Public Shared Function GetValue ( 
	type As Type,
	Optional mappingSchema As MappingSchema = Nothing
) As Object
```

**F#**<br />
``` F#
static member GetValue : 
        type : Type * 
        ?mappingSchema : MappingSchema 
(* Defaults:
        let _mappingSchema = defaultArg mappingSchema null
*)
-> Object 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br /><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> to get default value.</dd><dt>mappingSchema (Optional)</dt><dd>Type: <a href="T_CodeJam_Mapping_MappingSchema">CodeJam.Mapping.MappingSchema</a><br />An instance of <a href="T_CodeJam_Mapping_MappingSchema">MappingSchema</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />Default value of the provided <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>

## See Also


#### Reference
<a href="T_CodeJam_Mapping_DefaultValue">DefaultValue Class</a><br /><a href="Overload_CodeJam_Mapping_DefaultValue_GetValue">GetValue Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />