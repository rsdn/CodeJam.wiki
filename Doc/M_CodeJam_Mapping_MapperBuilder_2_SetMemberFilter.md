# MapperBuilder(*TFrom*, *TTo*).SetMemberFilter Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds a predicate to filter target members to map.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public MapperBuilder<TFrom, TTo> SetMemberFilter(
	Func<MemberAccessor, bool> predicate
)
```

**VB**<br />
``` VB
Public Function SetMemberFilter ( 
	predicate As Func(Of MemberAccessor, Boolean)
) As MapperBuilder(Of TFrom, TTo)
```

**F#**<br />
``` F#
member SetMemberFilter : 
        predicate : Func<MemberAccessor, bool> -> MapperBuilder<'TFrom, 'TTo> 

```


#### Parameters
&nbsp;<dl><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Reflection_MemberAccessor">MemberAccessor</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />Predicate to filter members to map.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder</a>(<a href="T_CodeJam_Mapping_MapperBuilder_2">*TFrom*</a>, <a href="T_CodeJam_Mapping_MapperBuilder_2">*TTo*</a>)<br />Returns this mapper.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />