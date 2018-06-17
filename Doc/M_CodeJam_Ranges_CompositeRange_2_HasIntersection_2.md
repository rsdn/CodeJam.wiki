# CompositeRange(*T*, *TKey*).HasIntersection Method (*T*, *T*)
 

Determines whether the composite has intersection with another range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public bool HasIntersection(
	T from,
	T to
)
```

**VB**<br />
``` VB
Public Function HasIntersection ( 
	from As T,
	to As T
) As Boolean
```

**F#**<br />
``` F#
member HasIntersection : 
        from : 'T * 
        to : 'T -> bool 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a><br />The boundary From value of the range to check.</dd><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a><br />The boundary To value of the range to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the composite range has intersection with another range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_HasIntersection">HasIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />