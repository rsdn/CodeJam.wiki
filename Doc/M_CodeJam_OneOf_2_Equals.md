# OneOf(*T1*, *T2*).Equals Method (OneOf(*T1*, *T2*))
 

Indicates whether the current object is equal to another object of the same type.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public abstract bool Equals(
	OneOf<T1, T2> other
)
```

**VB**<br />
``` VB
Public MustOverride Function Equals ( 
	other As OneOf(Of T1, T2)
) As Boolean
```

**F#**<br />
``` F#
abstract Equals : 
        other : OneOf<'T1, 'T2> -> bool 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_OneOf_2">CodeJam.OneOf</a>(<a href="T_CodeJam_OneOf_2">*T1*</a>, <a href="T_CodeJam_OneOf_2">*T2*</a>)<br />An object to compare with this object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` (`True` in Visual Basic) if the current object is equal to the *other* parameter; otherwise, `false` (`False` in Visual Basic).

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">IEquatable(T).Equals(T)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_OneOf_2">OneOf(T1, T2) Class</a><br /><a href="Overload_CodeJam_OneOf_2_Equals">Equals Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />