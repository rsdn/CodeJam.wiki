# Range(*T*, *TKey*).WithKey(*TKey2*) Method 
 

Creates a new range with the key specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Range<T, TKey2> WithKey<TKey2>(
	TKey2 key
)

```

**VB**<br />
``` VB
Public Function WithKey(Of TKey2) ( 
	key As TKey2
) As Range(Of T, TKey2)
```

**F#**<br />
``` F#
member WithKey : 
        key : 'TKey2 -> Range<'T, 'TKey2> 

```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: *TKey2*<br />The value of the new key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey2</dt><dd>The type of the new key.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, *TKey2*)<br />A new range with the key specified.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />