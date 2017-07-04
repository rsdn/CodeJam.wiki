# ValueOneOf(*T1*, *T2*).Create Method (*T2*)
 

Creates instance of <a href="T_CodeJam_OneOf_2">OneOf(T1, T2)</a> for value of type *T2*.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ValueOneOf<T1, T2> Create(
	T2 value
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	value As T2
) As ValueOneOf(Of T1, T2)
```

**F#**<br />
``` F#
static member Create : 
        value : 'T2 -> ValueOneOf<'T1, 'T2> 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_ValueOneOf_2">*T2*</a><br />Value of type *T2* to create instance from.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_ValueOneOf_2">ValueOneOf</a>(<a href="T_CodeJam_ValueOneOf_2">*T1*</a>, <a href="T_CodeJam_ValueOneOf_2">*T2*</a>)<br />Value of <a href="T_CodeJam_ValueOneOf_2">ValueOneOf(T1, T2)</a>.

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_2">ValueOneOf(T1, T2) Structure</a><br /><a href="Overload_CodeJam_ValueOneOf_2_Create">Create Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />