# ValueOption(*T*).Inequality Operator 
 _**\[This is preliminary documentation and is subject to change.\]**_

Unequality operator.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	ValueOption<T> left,
	ValueOption<T> right
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	left As ValueOption(Of T),
	right As ValueOption(Of T)
) As Boolean
```

**F#**<br />
``` F#
static let inline (<>)
        left : ValueOption<'T> * 
        right : ValueOption<'T>  : bool
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_CodeJam_ValueOption_1">CodeJam.ValueOption</a>(<a href="T_CodeJam_ValueOption_1">*T*</a>)<br />Left operand.</dd><dt>right</dt><dd>Type: <a href="T_CodeJam_ValueOption_1">CodeJam.ValueOption</a>(<a href="T_CodeJam_ValueOption_1">*T*</a>)<br />Right operand.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`True`, if *left* not equals *right*.

## See Also


#### Reference
<a href="T_CodeJam_ValueOption_1">ValueOption(T) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />