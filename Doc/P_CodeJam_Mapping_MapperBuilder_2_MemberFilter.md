# MapperBuilder(*TFrom*, *TTo*).MemberFilter Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Filters target members to map.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Func<MemberAccessor, bool> MemberFilter { get; set; }
```

**VB**<br />
``` VB
Public Property MemberFilter As Func(Of MemberAccessor, Boolean)
	Get
	Set
```

**F#**<br />
``` F#
abstract MemberFilter : Func<MemberAccessor, bool> with get, set
override MemberFilter : Func<MemberAccessor, bool> with get, set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Reflection_MemberAccessor">MemberAccessor</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)

#### Implements
<a href="P_CodeJam_Mapping_IMapperBuilder_MemberFilter">IMapperBuilder.MemberFilter</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />