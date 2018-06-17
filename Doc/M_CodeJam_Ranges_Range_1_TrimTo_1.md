# Range(*T*).TrimTo Method (*T*)
 

Trims the range from the right.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Range<T> TrimTo(
	T to
)
```

**VB**<br />
``` VB
Public Function TrimTo ( 
	to As T
) As Range(Of T)
```

**F#**<br />
``` F#
member TrimTo : 
        to : 'T -> Range<'T> 

```


#### Parameters
&nbsp;<dl><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">*T*</a><br />A new value To.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(<a href="T_CodeJam_Ranges_Range_1">*T*</a>)<br />A range with a new To boundary or the source fange if the new boundary is greater than original or an empty range if the new To boundary is less than From boundary of the range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_1">Range(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_1_TrimTo">TrimTo Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />