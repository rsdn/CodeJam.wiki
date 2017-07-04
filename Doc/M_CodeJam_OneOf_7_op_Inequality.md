# OneOf(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*).Inequality Operator 
 

Unequality operator.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	OneOf<T1, T2, T3, T4, T5, T6, T7> left,
	OneOf<T1, T2, T3, T4, T5, T6, T7> right
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	left As OneOf(Of T1, T2, T3, T4, T5, T6, T7),
	right As OneOf(Of T1, T2, T3, T4, T5, T6, T7)
) As Boolean
```

**F#**<br />
``` F#
static let inline (<>)
        left : OneOf<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7> * 
        right : OneOf<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7>  : bool
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_CodeJam_OneOf_7">CodeJam.OneOf</a>(<a href="T_CodeJam_OneOf_7">*T1*</a>, <a href="T_CodeJam_OneOf_7">*T2*</a>, <a href="T_CodeJam_OneOf_7">*T3*</a>, <a href="T_CodeJam_OneOf_7">*T4*</a>, <a href="T_CodeJam_OneOf_7">*T5*</a>, <a href="T_CodeJam_OneOf_7">*T6*</a>, <a href="T_CodeJam_OneOf_7">*T7*</a>)<br />Left parameter.</dd><dt>right</dt><dd>Type: <a href="T_CodeJam_OneOf_7">CodeJam.OneOf</a>(<a href="T_CodeJam_OneOf_7">*T1*</a>, <a href="T_CodeJam_OneOf_7">*T2*</a>, <a href="T_CodeJam_OneOf_7">*T3*</a>, <a href="T_CodeJam_OneOf_7">*T4*</a>, <a href="T_CodeJam_OneOf_7">*T5*</a>, <a href="T_CodeJam_OneOf_7">*T6*</a>, <a href="T_CodeJam_OneOf_7">*T7*</a>)<br />Right parameter</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *left* not equals to *right*

## See Also


#### Reference
<a href="T_CodeJam_OneOf_7">OneOf(T1, T2, T3, T4, T5, T6, T7) Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />