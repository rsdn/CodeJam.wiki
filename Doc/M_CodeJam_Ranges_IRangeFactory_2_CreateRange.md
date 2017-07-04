# IRangeFactory(*T*, *TRange*).CreateRange Method 
 

Creates a new instance of the range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
TRange CreateRange(
	RangeBoundaryFrom<T> from,
	RangeBoundaryTo<T> to
)
```

**VB**<br />
``` VB
Function CreateRange ( 
	from As RangeBoundaryFrom(Of T),
	to As RangeBoundaryTo(Of T)
) As TRange
```

**F#**<br />
``` F#
abstract CreateRange : 
        from : RangeBoundaryFrom<'T> * 
        to : RangeBoundaryTo<'T> -> 'TRange 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_IRangeFactory_2">*T*</a>)<br />Boundary From.</dd><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(<a href="T_CodeJam_Ranges_IRangeFactory_2">*T*</a>)<br />Boundary To.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_IRangeFactory_2">*TRange*</a><br />A new instance of the range with specified From-To boundaries.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_IRangeFactory_2">IRangeFactory(T, TRange) Interface</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />