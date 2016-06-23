# Option(*T*).Inequality Operator 
 _**\[This is preliminary documentation and is subject to change.\]**_

Unequality operator.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	Option<T> left,
	Option<T> right
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	left As Option(Of T),
	right As Option(Of T)
) As Boolean
```

**F#**<br />
``` F#
static let inline (<>)
        left : Option<'T> * 
        right : Option<'T>  : bool
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_CodeJam_Option_1">CodeJam.Option</a>(<a href="T_CodeJam_Option_1">*T*</a>)<br />Left operand.</dd><dt>right</dt><dd>Type: <a href="T_CodeJam_Option_1">CodeJam.Option</a>(<a href="T_CodeJam_Option_1">*T*</a>)<br />Right operand.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`True`, if *left* not equals *right*.

## See Also


#### Reference
<a href="T_CodeJam_Option_1">Option(T) Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />