# Range(*T*, *TKey*).TrimFrom Method (*T*)
 

Trims the range from the left.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Range<T, TKey> TrimFrom(
	T from
)
```

**VB**<br />
``` VB
Public Function TrimFrom ( 
	from As T
) As Range(Of T, TKey)
```

**F#**<br />
``` F#
member TrimFrom : 
        from : 'T -> Range<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">*T*</a><br />A new value From.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, <a href="T_CodeJam_Ranges_Range_2">*TKey*</a>)<br />A range with a new From boundary or the source fange if the new boundary is less than original or an empty range if the new From boundary is greater than To boundary of the range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_2_TrimFrom">TrimFrom Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />