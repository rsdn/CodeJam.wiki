# ComparerBuilder(*T*).GetGetHashCodeFunc Method (Expression(Func(*T*, Object))[])
 

Returns GetHashCode function for provided members for type T to compare.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Func<T, int> GetGetHashCodeFunc(
	params Expression<Func<T, Object>>[] members
)
```

**VB**<br />
``` VB
Public Shared Function GetGetHashCodeFunc ( 
	ParamArray members As Expression(Of Func(Of T, Object))()
) As Func(Of T, Integer)
```

**F#**<br />
``` F#
static member GetGetHashCodeFunc : 
        members : Expression<Func<'T, Object>>[] -> Func<'T, int> 

```


#### Parameters
&nbsp;<dl><dt>members</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Collections_ComparerBuilder_1">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>))[]<br />Members to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Collections_ComparerBuilder_1">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />GetHashCode function.

## See Also


#### Reference
<a href="T_CodeJam_Collections_ComparerBuilder_1">ComparerBuilder(T) Class</a><br /><a href="Overload_CodeJam_Collections_ComparerBuilder_1_GetGetHashCodeFunc">GetGetHashCodeFunc Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />