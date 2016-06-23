# ComparerBuilder(*T*).GetEqualityComparer Method (Func(TypeAccessor(*T*), IEnumerable(MemberAccessor)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns implementations of the <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> generic interface based on provided object public members equality.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IEqualityComparer<T> GetEqualityComparer(
	Func<TypeAccessor<T>, IEnumerable<MemberAccessor>> membersToCompare
)
```

**VB**<br />
``` VB
Public Shared Function GetEqualityComparer ( 
	membersToCompare As Func(Of TypeAccessor(Of T), IEnumerable(Of MemberAccessor))
) As IEqualityComparer(Of T)
```

**F#**<br />
``` F#
static member GetEqualityComparer : 
        membersToCompare : Func<TypeAccessor<'T>, IEnumerable<MemberAccessor>> -> IEqualityComparer<'T> 

```


#### Parameters
&nbsp;<dl><dt>membersToCompare</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Reflection_TypeAccessor_1">TypeAccessor</a>(<a href="T_CodeJam_Collections_ComparerBuilder_1">*T*</a>), <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_Reflection_MemberAccessor">MemberAccessor</a>))<br />A function that returns members to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a>(<a href="T_CodeJam_Collections_ComparerBuilder_1">*T*</a>)<br />Instance of <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_ComparerBuilder_1">ComparerBuilder(T) Class</a><br /><a href="Overload_CodeJam_Collections_ComparerBuilder_1_GetEqualityComparer">GetEqualityComparer Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />