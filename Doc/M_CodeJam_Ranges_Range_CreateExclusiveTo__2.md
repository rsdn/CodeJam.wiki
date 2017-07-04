# Range.CreateExclusiveTo(*T*, *TKey*) Method (*T*, *T*, *TKey*)
 

Creates the range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T, TKey> CreateExclusiveTo<T, TKey>(
	T fromValue,
	T toValue,
	TKey key
)

```

**VB**<br />
``` VB
Public Shared Function CreateExclusiveTo(Of T, TKey) ( 
	fromValue As T,
	toValue As T,
	key As TKey
) As Range(Of T, TKey)
```

**F#**<br />
``` F#
static member CreateExclusiveTo : 
        fromValue : 'T * 
        toValue : 'T * 
        key : 'TKey -> Range<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>fromValue</dt><dd>Type: *T*<br />The value of the boundary From inclusive.</dd><dt>toValue</dt><dd>Type: *T*<br />The value of the boundary To exclusive.</dd><dt>key</dt><dd>Type: *TKey*<br />The value of the range key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey*)<br />A new range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="Overload_CodeJam_Ranges_Range_CreateExclusiveTo">CreateExclusiveTo Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />