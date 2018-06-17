# ValueOneOf(*T1*, *T2*).Equals Method (ValueOneOf(*T1*, *T2*))
 

Indicates whether the current object is equal to another object of the same type.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public bool Equals(
	ValueOneOf<T1, T2> other
)
```

**VB**<br />
``` VB
Public Function Equals ( 
	other As ValueOneOf(Of T1, T2)
) As Boolean
```

**F#**<br />
``` F#
abstract Equals : 
        other : ValueOneOf<'T1, 'T2> -> bool 
override Equals : 
        other : ValueOneOf<'T1, 'T2> -> bool 
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_ValueOneOf_2">CodeJam.ValueOneOf</a>(<a href="T_CodeJam_ValueOneOf_2">*T1*</a>, <a href="T_CodeJam_ValueOneOf_2">*T2*</a>)<br />An object to compare with this object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` (`True` in Visual Basic) if the current object is equal to the *other* parameter; otherwise, `false` (`False` in Visual Basic).

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">IEquatable(T).Equals(T)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_2">ValueOneOf(T1, T2) Structure</a><br /><a href="Overload_CodeJam_ValueOneOf_2_Equals">Equals Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />