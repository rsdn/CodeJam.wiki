# CompositeRange(*T*, *TKey*).HasIntersection(*TKey2*) Method (CompositeRange(*T*, *TKey2*))
 

Determines whether the composite range has intersection with another range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public bool HasIntersection<TKey2>(
	CompositeRange<T, TKey2> other
)

```

**VB**<br />
``` VB
Public Function HasIntersection(Of TKey2) ( 
	other As CompositeRange(Of T, TKey2)
) As Boolean
```

**F#**<br />
``` F#
member HasIntersection : 
        other : CompositeRange<'T, 'TKey2> -> bool 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CodeJam.Ranges.CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, *TKey2*)<br />The range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey2</dt><dd>The type of the key of another range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the composite range has intersection with another range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_HasIntersection">HasIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />