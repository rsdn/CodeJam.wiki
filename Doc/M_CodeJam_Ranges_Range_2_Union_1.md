# Range(*T*, *TKey*).Union Method (*T*)
 

Returns a union range containing original range and the *value*.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Range<T, TKey> Union(
	T value
)
```

**VB**<br />
``` VB
Public Function Union ( 
	value As T
) As Range(Of T, TKey)
```

**F#**<br />
``` F#
member Union : 
        value : 'T -> Range<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">*T*</a><br />The value to be included in range.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, <a href="T_CodeJam_Ranges_Range_2">*TKey*</a>)<br />A union range containing both of the ranges.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_2_Union">Union Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />