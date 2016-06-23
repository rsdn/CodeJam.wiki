# MappingSchema.GetMapValues Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns mapping values for provided enum type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public virtual MapValue[] GetMapValues(
	Type type
)
```

**VB**<br />
``` VB
Public Overridable Function GetMapValues ( 
	type As Type
) As MapValue()
```

**F#**<br />
``` F#
abstract GetMapValues : 
        type : Type -> MapValue[] 
override GetMapValues : 
        type : Type -> MapValue[] 
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to get mapping values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Mapping_MapValue">MapValue</a>[]<br />Array of mapping values.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*type* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />