# ValueOneOf(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*, *T8*).Inequality Operator 
 

Unequality operator.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	ValueOneOf<T1, T2, T3, T4, T5, T6, T7, T8> left,
	ValueOneOf<T1, T2, T3, T4, T5, T6, T7, T8> right
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	left As ValueOneOf(Of T1, T2, T3, T4, T5, T6, T7, T8),
	right As ValueOneOf(Of T1, T2, T3, T4, T5, T6, T7, T8)
) As Boolean
```

**F#**<br />
``` F#
static let inline (<>)
        left : ValueOneOf<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7, 'T8> * 
        right : ValueOneOf<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7, 'T8>  : bool
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_CodeJam_ValueOneOf_8">CodeJam.ValueOneOf</a>(<a href="T_CodeJam_ValueOneOf_8">*T1*</a>, <a href="T_CodeJam_ValueOneOf_8">*T2*</a>, <a href="T_CodeJam_ValueOneOf_8">*T3*</a>, <a href="T_CodeJam_ValueOneOf_8">*T4*</a>, <a href="T_CodeJam_ValueOneOf_8">*T5*</a>, <a href="T_CodeJam_ValueOneOf_8">*T6*</a>, <a href="T_CodeJam_ValueOneOf_8">*T7*</a>, <a href="T_CodeJam_ValueOneOf_8">*T8*</a>)<br />Left parameter.</dd><dt>right</dt><dd>Type: <a href="T_CodeJam_ValueOneOf_8">CodeJam.ValueOneOf</a>(<a href="T_CodeJam_ValueOneOf_8">*T1*</a>, <a href="T_CodeJam_ValueOneOf_8">*T2*</a>, <a href="T_CodeJam_ValueOneOf_8">*T3*</a>, <a href="T_CodeJam_ValueOneOf_8">*T4*</a>, <a href="T_CodeJam_ValueOneOf_8">*T5*</a>, <a href="T_CodeJam_ValueOneOf_8">*T6*</a>, <a href="T_CodeJam_ValueOneOf_8">*T7*</a>, <a href="T_CodeJam_ValueOneOf_8">*T8*</a>)<br />Right parameter</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *left* not equals to *right*

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_8">ValueOneOf(T1, T2, T3, T4, T5, T6, T7, T8) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />