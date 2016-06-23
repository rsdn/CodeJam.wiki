# ComparerBuilder(*T*).GetEqualityComparer Method (Expression(Func(*T*, Object))[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns implementations of the <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> generic interface based on provided object public members equality.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IEqualityComparer<T> GetEqualityComparer(
	params Expression<Func<T, Object>>[] membersToCompare
)
```

**VB**<br />
``` VB
Public Shared Function GetEqualityComparer ( 
	ParamArray membersToCompare As Expression(Of Func(Of T, Object))()
) As IEqualityComparer(Of T)
```

**F#**<br />
``` F#
static member GetEqualityComparer : 
        membersToCompare : Expression<Func<'T, Object>>[] -> IEqualityComparer<'T> 

```


#### Parameters
&nbsp;<dl><dt>membersToCompare</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Collections_ComparerBuilder_1">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>))[]<br />Members to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a>(<a href="T_CodeJam_Collections_ComparerBuilder_1">*T*</a>)<br />Instance of <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_ComparerBuilder_1">ComparerBuilder(T) Class</a><br /><a href="Overload_CodeJam_Collections_ComparerBuilder_1_GetEqualityComparer">GetEqualityComparer Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />