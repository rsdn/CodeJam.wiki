# ComparerBuilder(*T*).GetGetHashCodeFunc Method (IEnumerable(MemberAccessor))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns GetHashCode function for provided members for type T to compare.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Func<T, int> GetGetHashCodeFunc(
	IEnumerable<MemberAccessor> members
)
```

**VB**<br />
``` VB
Public Shared Function GetGetHashCodeFunc ( 
	members As IEnumerable(Of MemberAccessor)
) As Func(Of T, Integer)
```

**F#**<br />
``` F#
static member GetGetHashCodeFunc : 
        members : IEnumerable<MemberAccessor> -> Func<'T, int> 

```


#### Parameters
&nbsp;<dl><dt>members</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_CodeJam_Reflection_MemberAccessor">MemberAccessor</a>)<br />Members to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Collections_ComparerBuilder_1">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />GetHashCode function.

## See Also


#### Reference
<a href="T_CodeJam_Collections_ComparerBuilder_1">ComparerBuilder(T) Class</a><br /><a href="Overload_CodeJam_Collections_ComparerBuilder_1_GetGetHashCodeFunc">GetGetHashCodeFunc Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />