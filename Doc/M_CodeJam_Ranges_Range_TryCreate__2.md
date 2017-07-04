# Range.TryCreate(*T*, *TKey*) Method (RangeBoundaryFrom(*T*), RangeBoundaryTo(*T*), *TKey*)
 

Tries to create the range. Returns empty range if failed.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T, TKey> TryCreate<T, TKey>(
	RangeBoundaryFrom<T> from,
	RangeBoundaryTo<T> to,
	TKey key
)

```

**VB**<br />
``` VB
Public Shared Function TryCreate(Of T, TKey) ( 
	from As RangeBoundaryFrom(Of T),
	to As RangeBoundaryTo(Of T),
	key As TKey
) As Range(Of T, TKey)
```

**F#**<br />
``` F#
static member TryCreate : 
        from : RangeBoundaryFrom<'T> * 
        to : RangeBoundaryTo<'T> * 
        key : 'TKey -> Range<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(*T*)<br />Boundary From.</dd><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(*T*)<br />Boundary To.</dd><dt>key</dt><dd>Type: *TKey*<br />The value of the range key</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey*)<br />A new range or empty range if the boundaries forms invalid range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="Overload_CodeJam_Ranges_Range_TryCreate">TryCreate Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />