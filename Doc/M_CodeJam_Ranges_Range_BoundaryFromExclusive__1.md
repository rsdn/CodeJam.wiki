# Range.BoundaryFromExclusive(*T*) Method 
 

Exclusive boundary From factory method.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static RangeBoundaryFrom<T> BoundaryFromExclusive<T>(
	T fromValue
)

```

**VB**<br />
``` VB
Public Shared Function BoundaryFromExclusive(Of T) ( 
	fromValue As T
) As RangeBoundaryFrom(Of T)
```

**F#**<br />
``` F#
static member BoundaryFromExclusive : 
        fromValue : 'T -> RangeBoundaryFrom<'T> 

```


#### Parameters
&nbsp;<dl><dt>fromValue</dt><dd>Type: *T*<br />From value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the boundary value.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom</a>(*T*)<br />New exclusive boundary From, or negative infinity boundary if the *fromValue* is `null` or equals to NegativeInfinity static field of the *T*. or empty boundary if the *fromValue* equals to NaN static field of the *T*.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />