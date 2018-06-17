# Range(*T*).ExtendFrom Method (RangeBoundaryFrom(*T*))
 

Extends the range from the left.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Range<T> ExtendFrom(
	RangeBoundaryFrom<T> from
)
```

**VB**<br />
``` VB
Public Function ExtendFrom ( 
	from As RangeBoundaryFrom(Of T)
) As Range(Of T)
```

**F#**<br />
``` F#
member ExtendFrom : 
        from : RangeBoundaryFrom<'T> -> Range<'T> 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_Range_1">*T*</a>)<br />A new boundary From.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(<a href="T_CodeJam_Ranges_Range_1">*T*</a>)<br />A range with a new From boundary or the source fange if the new boundary is greater than original.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_1">Range(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_1_ExtendFrom">ExtendFrom Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />