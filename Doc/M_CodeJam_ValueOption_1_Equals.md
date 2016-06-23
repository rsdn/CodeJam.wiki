# ValueOption(*T*).Equals Method (ValueOption(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Indicates whether the current object is equal to another object of the same type.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool Equals(
	ValueOption<T> other
)
```

**VB**<br />
``` VB
Public Function Equals ( 
	other As ValueOption(Of T)
) As Boolean
```

**F#**<br />
``` F#
abstract Equals : 
        other : ValueOption<'T> -> bool 
override Equals : 
        other : ValueOption<'T> -> bool 
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_ValueOption_1">CodeJam.ValueOption</a>(<a href="T_CodeJam_ValueOption_1">*T*</a>)<br />An object to compare with this object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the current object is equal to the *other* parameter; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">IEquatable(T).Equals(T)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_ValueOption_1">ValueOption(T) Structure</a><br /><a href="Overload_CodeJam_ValueOption_1_Equals">Equals Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />