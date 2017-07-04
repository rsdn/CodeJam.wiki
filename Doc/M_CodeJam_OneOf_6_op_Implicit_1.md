# OneOf(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*)&nbsp;Implicit Conversion (*T2* to OneOf(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*))
 

Implicit cast operator.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static implicit operator OneOf<T1, T2, T3, T4, T5, T6> (
	T2 value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As T2
) As OneOf(Of T1, T2, T3, T4, T5, T6)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_OneOf_6">*T2*</a><br />The parameter.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_OneOf_6">OneOf</a>(<a href="T_CodeJam_OneOf_6">*T1*</a>, <a href="T_CodeJam_OneOf_6">*T2*</a>, <a href="T_CodeJam_OneOf_6">*T3*</a>, <a href="T_CodeJam_OneOf_6">*T4*</a>, <a href="T_CodeJam_OneOf_6">*T5*</a>, <a href="T_CodeJam_OneOf_6">*T6*</a>)<br />Instance of <a href="T_CodeJam_OneOf_6">OneOf(T1, T2, T3, T4, T5, T6)</a> for value of type *T2*.

## See Also


#### Reference
<a href="T_CodeJam_OneOf_6">OneOf(T1, T2, T3, T4, T5, T6) Class</a><br /><a href="Overload_CodeJam_OneOf_6_op_Implicit">Implicit Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />