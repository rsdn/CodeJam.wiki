# CompositeRange(*T*, *TKey*).Except(*TKey2*) Method (CompositeRange(*T*, *TKey2*))
 

Returns source range with other range excluded.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T, TKey> Except<TKey2>(
	CompositeRange<T, TKey2> other
)

```

**VB**<br />
``` VB
Public Function Except(Of TKey2) ( 
	other As CompositeRange(Of T, TKey2)
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
member Except : 
        other : CompositeRange<'T, 'TKey2> -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CodeJam.Ranges.CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, *TKey2*)<br />The range to intersect with.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey2</dt><dd>The type of the key of another range.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />Source range with other range excluded.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_Except">Except Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />