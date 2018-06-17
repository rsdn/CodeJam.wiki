# CompositeRange(*T*, *TKey*).WithKeys(*TKey2*) Method (Func(*TKey*, *TKey2*))
 

Creates a new composite range with the key specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T, TKey2> WithKeys<TKey2>(
	Func<TKey, TKey2> keySelector
)

```

**VB**<br />
``` VB
Public Function WithKeys(Of TKey2) ( 
	keySelector As Func(Of TKey, TKey2)
) As CompositeRange(Of T, TKey2)
```

**F#**<br />
``` F#
member WithKeys : 
        keySelector : Func<'TKey, 'TKey2> -> CompositeRange<'T, 'TKey2> 

```


#### Parameters
&nbsp;<dl><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>, *TKey2*)<br />Callback to obtain a value for the range key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey2</dt><dd>The type of the new key.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, *TKey2*)<br />A new composite range with the key specified.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_WithKeys">WithKeys Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />