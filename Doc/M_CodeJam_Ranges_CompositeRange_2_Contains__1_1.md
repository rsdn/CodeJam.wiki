# CompositeRange(*T*, *TKey*).Contains(*TKey2*) Method (Range(*T*, *TKey2*))
 

Determines whether the composite range contains another range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public bool Contains<TKey2>(
	Range<T, TKey2> other
)

```

**VB**<br />
``` VB
Public Function Contains(Of TKey2) ( 
	other As Range(Of T, TKey2)
) As Boolean
```

**F#**<br />
``` F#
member Contains : 
        other : Range<'T, 'TKey2> -> bool 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, *TKey2*)<br />The range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey2</dt><dd>The type of the other range key</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the composite range contains another range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_Contains">Contains Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />