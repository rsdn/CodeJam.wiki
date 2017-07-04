# Range.BoundaryToExclusive(*T*) Method 
 

Exclusive boundary To factory method.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static RangeBoundaryTo<T> BoundaryToExclusive<T>(
	T toValue
)

```

**VB**<br />
``` VB
Public Shared Function BoundaryToExclusive(Of T) ( 
	toValue As T
) As RangeBoundaryTo(Of T)
```

**F#**<br />
``` F#
static member BoundaryToExclusive : 
        toValue : 'T -> RangeBoundaryTo<'T> 

```


#### Parameters
&nbsp;<dl><dt>toValue</dt><dd>Type: *T*<br />To value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the boundary value.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">RangeBoundaryTo</a>(*T*)<br />New exclusive boundary To, or positive infinity boundary if the *toValue* is `null` or equals to PositiveInfinity static field of the *T*. or empty boundary if the *toValue* equals to NaN static field of the *T*.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />