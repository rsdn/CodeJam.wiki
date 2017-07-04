# Range.TryCreateExclusiveFrom(*T*, *TKey*) Method (*T*, *T*, *TKey*)
 

Tries to create the range. Returns empty range if failed.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T, TKey> TryCreateExclusiveFrom<T, TKey>(
	T fromValue,
	T toValue,
	TKey key
)

```

**VB**<br />
``` VB
Public Shared Function TryCreateExclusiveFrom(Of T, TKey) ( 
	fromValue As T,
	toValue As T,
	key As TKey
) As Range(Of T, TKey)
```

**F#**<br />
``` F#
static member TryCreateExclusiveFrom : 
        fromValue : 'T * 
        toValue : 'T * 
        key : 'TKey -> Range<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>fromValue</dt><dd>Type: *T*<br />The value of the boundary From exclusive.</dd><dt>toValue</dt><dd>Type: *T*<br />The value of the boundary To inclusive.</dd><dt>key</dt><dd>Type: *TKey*<br />The value of the range key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey*)<br />A new range or empty range if the boundaries forms invalid range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="Overload_CodeJam_Ranges_Range_TryCreateExclusiveFrom">TryCreateExclusiveFrom Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />