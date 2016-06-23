# ComparerBuilder(*T*).GetEqualsFunc Method (IEnumerable(MemberAccessor))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns GetEqualsFunc function for provided members for type T to compare.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Func<T, T, bool> GetEqualsFunc(
	IEnumerable<MemberAccessor> members
)
```

**VB**<br />
``` VB
Public Shared Function GetEqualsFunc ( 
	members As IEnumerable(Of MemberAccessor)
) As Func(Of T, T, Boolean)
```

**F#**<br />
``` F#
static member GetEqualsFunc : 
        members : IEnumerable<MemberAccessor> -> Func<'T, 'T, bool> 

```


#### Parameters
&nbsp;<dl><dt>members</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_CodeJam_Reflection_MemberAccessor">MemberAccessor</a>)<br />Members to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(<a href="T_CodeJam_Collections_ComparerBuilder_1">*T*</a>, <a href="T_CodeJam_Collections_ComparerBuilder_1">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />GetEqualsFunc function.

## See Also


#### Reference
<a href="T_CodeJam_Collections_ComparerBuilder_1">ComparerBuilder(T) Class</a><br /><a href="Overload_CodeJam_Collections_ComparerBuilder_1_GetEqualsFunc">GetEqualsFunc Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />