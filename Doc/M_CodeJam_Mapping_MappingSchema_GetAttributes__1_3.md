# MappingSchema.GetAttributes(*T*) Method (Type, Func(*T*, String), Boolean)
 

Returns custom attributes applied to provided type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public T[] GetAttributes<T>(
	Type type,
	Func<T, string> configGetter,
	bool inherit = true
)
where T : Attribute

```

**VB**<br />
``` VB
Public Function GetAttributes(Of T As Attribute) ( 
	type As Type,
	configGetter As Func(Of T, String),
	Optional inherit As Boolean = true
) As T()
```

**F#**<br />
``` F#
member GetAttributes : 
        type : Type * 
        configGetter : Func<'T, string> * 
        ?inherit : bool 
(* Defaults:
        let _inherit = defaultArg inherit true
*)
-> 'T[]  when 'T : Attribute

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Object type</dd><dt>configGetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />A function that returns configuration value is supported by the attribute.</dd><dt>inherit (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br /><b>true</b> to search this member's inheritance chain to find the attributes; otherwise, <b>false</b>.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of attribute to search for. Only attributes that are assignable to this type are returned.</dd></dl>

#### Return Value
Type: *T*[]<br />Array of custom attributes.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="Overload_CodeJam_Mapping_MappingSchema_GetAttributes">GetAttributes Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />