# Range(*T*, *TKey*).StartsAfter(*TKey2*) Method (Range(*T*, *TKey2*))
 

Determines whether the range starts after the range specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public bool StartsAfter<TKey2>(
	Range<T, TKey2> other
)

```

**VB**<br />
``` VB
Public Function StartsAfter(Of TKey2) ( 
	other As Range(Of T, TKey2)
) As Boolean
```

**F#**<br />
``` F#
member StartsAfter : 
        other : Range<'T, 'TKey2> -> bool 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, *TKey2*)<br />The range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey2</dt><dd>The type of the key of another range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the range starts after another range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_2_StartsAfter">StartsAfter Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />