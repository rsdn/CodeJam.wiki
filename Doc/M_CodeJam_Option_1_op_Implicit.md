# Option(*T*)&nbsp;Implicit Conversion (*T* to Option(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates a new object initialized to a specified value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static implicit operator Option<T> (
	T value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As T
) As Option(Of T)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_Option_1">*T*</a><br />Value to convert.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Option_1">Option</a>(<a href="T_CodeJam_Option_1">*T*</a>)<br />Instance of <a href="T_CodeJam_Option_1_Some">Option(T).Some</a>.

## See Also


#### Reference
<a href="T_CodeJam_Option_1">Option(T) Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />