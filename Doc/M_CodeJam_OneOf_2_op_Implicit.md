# OneOf(*T1*, *T2*)&nbsp;Implicit Conversion (*T1* to OneOf(*T1*, *T2*))
 

Implicit cast operator.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static implicit operator OneOf<T1, T2> (
	T1 value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As T1
) As OneOf(Of T1, T2)
```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_OneOf_2">*T1*</a><br />The parameter.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_OneOf_2">OneOf</a>(<a href="T_CodeJam_OneOf_2">*T1*</a>, <a href="T_CodeJam_OneOf_2">*T2*</a>)<br />Instance of <a href="T_CodeJam_OneOf_2">OneOf(T1, T2)</a> for value of type *T1*.

## See Also


#### Reference
<a href="T_CodeJam_OneOf_2">OneOf(T1, T2) Class</a><br /><a href="Overload_CodeJam_OneOf_2_op_Implicit">Implicit Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />