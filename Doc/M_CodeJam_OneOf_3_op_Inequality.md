# OneOf(*T1*, *T2*, *T3*).Inequality Operator 
 

Unequality operator.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	OneOf<T1, T2, T3> left,
	OneOf<T1, T2, T3> right
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	left As OneOf(Of T1, T2, T3),
	right As OneOf(Of T1, T2, T3)
) As Boolean
```

**F#**<br />
``` F#
static let inline (<>)
        left : OneOf<'T1, 'T2, 'T3> * 
        right : OneOf<'T1, 'T2, 'T3>  : bool
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_CodeJam_OneOf_3">CodeJam.OneOf</a>(<a href="T_CodeJam_OneOf_3">*T1*</a>, <a href="T_CodeJam_OneOf_3">*T2*</a>, <a href="T_CodeJam_OneOf_3">*T3*</a>)<br />Left parameter.</dd><dt>right</dt><dd>Type: <a href="T_CodeJam_OneOf_3">CodeJam.OneOf</a>(<a href="T_CodeJam_OneOf_3">*T1*</a>, <a href="T_CodeJam_OneOf_3">*T2*</a>, <a href="T_CodeJam_OneOf_3">*T3*</a>)<br />Right parameter</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *left* not equals to *right*

## See Also


#### Reference
<a href="T_CodeJam_OneOf_3">OneOf(T1, T2, T3) Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />