# CompositeRange.Create(*T*) Method (Range(*T*)[])
 

Creates the composite range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T> Create<T>(
	params Range<T>[] ranges
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of T) ( 
	ParamArray ranges As Range(Of T)()
) As CompositeRange(Of T)
```

**F#**<br />
``` F#
static member Create : 
        ranges : Range<'T>[] -> CompositeRange<'T> 

```


#### Parameters
&nbsp;<dl><dt>ranges</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(*T*)[]<br />The ranges.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*)<br />A new composite range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange">CompositeRange Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_Create">Create Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />