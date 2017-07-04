# ValueOneOf(*T1*, *T2*, *T3*, *T4*).Inequality Operator 
 

Unequality operator.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	ValueOneOf<T1, T2, T3, T4> left,
	ValueOneOf<T1, T2, T3, T4> right
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	left As ValueOneOf(Of T1, T2, T3, T4),
	right As ValueOneOf(Of T1, T2, T3, T4)
) As Boolean
```

**F#**<br />
``` F#
static let inline (<>)
        left : ValueOneOf<'T1, 'T2, 'T3, 'T4> * 
        right : ValueOneOf<'T1, 'T2, 'T3, 'T4>  : bool
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_CodeJam_ValueOneOf_4">CodeJam.ValueOneOf</a>(<a href="T_CodeJam_ValueOneOf_4">*T1*</a>, <a href="T_CodeJam_ValueOneOf_4">*T2*</a>, <a href="T_CodeJam_ValueOneOf_4">*T3*</a>, <a href="T_CodeJam_ValueOneOf_4">*T4*</a>)<br />Left parameter.</dd><dt>right</dt><dd>Type: <a href="T_CodeJam_ValueOneOf_4">CodeJam.ValueOneOf</a>(<a href="T_CodeJam_ValueOneOf_4">*T1*</a>, <a href="T_CodeJam_ValueOneOf_4">*T2*</a>, <a href="T_CodeJam_ValueOneOf_4">*T3*</a>, <a href="T_CodeJam_ValueOneOf_4">*T4*</a>)<br />Right parameter</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *left* not equals to *right*

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_4">ValueOneOf(T1, T2, T3, T4) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />