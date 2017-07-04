# ValueOneOf(*T1*, *T2*)&nbsp;Implicit Conversion (*T1* to ValueOneOf(*T1*, *T2*))
 

Implicit cast operator.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static implicit operator ValueOneOf<T1, T2> (
	T1 value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As T1
) As ValueOneOf(Of T1, T2)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_ValueOneOf_2">*T1*</a><br />The parameter.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_ValueOneOf_2">ValueOneOf</a>(<a href="T_CodeJam_ValueOneOf_2">*T1*</a>, <a href="T_CodeJam_ValueOneOf_2">*T2*</a>)<br />Instance of <a href="T_CodeJam_ValueOneOf_2">ValueOneOf(T1, T2)</a> for value of type *T1*.

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_2">ValueOneOf(T1, T2) Structure</a><br /><a href="Overload_CodeJam_ValueOneOf_2_op_Implicit">Implicit Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />