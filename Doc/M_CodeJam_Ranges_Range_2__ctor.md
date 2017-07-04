# Range(*T*, *TKey*) Constructor (RangeBoundaryFrom(*T*), RangeBoundaryTo(*T*), *TKey*)
 

Creates instance of 

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public Range(
	RangeBoundaryFrom<T> from,
	RangeBoundaryTo<T> to,
	TKey key
)
```

**VB**<br />
``` VB
Public Sub New ( 
	from As RangeBoundaryFrom(Of T),
	to As RangeBoundaryTo(Of T),
	key As TKey
)
```

**F#**<br />
``` F#
new : 
        from : RangeBoundaryFrom<'T> * 
        to : RangeBoundaryTo<'T> * 
        key : 'TKey -> Range
```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>)<br />Boundary From.</dd><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>)<br />Boundary To.</dd><dt>key</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">*TKey*</a><br />The value of the range key.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_2__ctor">Range(T, TKey) Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range(T)</a><br />