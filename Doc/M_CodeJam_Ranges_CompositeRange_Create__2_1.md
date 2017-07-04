# CompositeRange.Create(*T*, *TKey*) Method (Range(*T*, *TKey*)[])
 

Creates the composite range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T, TKey> Create<T, TKey>(
	params Range<T, TKey>[] ranges
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of T, TKey) ( 
	ParamArray ranges As Range(Of T, TKey)()
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
static member Create : 
        ranges : Range<'T, 'TKey>[] -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>ranges</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(*T*, *TKey*)[]<br />The ranges.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T*, *TKey*)<br />A new composite range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange">CompositeRange Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_Create">Create Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />