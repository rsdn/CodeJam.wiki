# CompositeRange(*T*).ExtendFrom Method (*T*)
 

Extends the range from the left.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T> ExtendFrom(
	T from
)
```

**VB**<br />
``` VB
Public Function ExtendFrom ( 
	from As T
) As CompositeRange(Of T)
```

**F#**<br />
``` F#
member ExtendFrom : 
        from : 'T -> CompositeRange<'T> 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a><br />A new value From.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a>)<br />A range with a new From boundary or the source fange if the new boundary is greater than original.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_1_ExtendFrom">ExtendFrom Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />