# CompositeRange(*T*).Except Method (*T*, *T*)
 

Returns source range with other range excluded.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T> Except(
	T from,
	T to
)
```

**VB**<br />
``` VB
Public Function Except ( 
	from As T,
	to As T
) As CompositeRange(Of T)
```

**F#**<br />
``` F#
member Except : 
        from : 'T * 
        to : 'T -> CompositeRange<'T> 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a><br />The boundary From value.</dd><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a><br />The boundary To value.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a>)<br />Source range with other range excluded.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_1_Except">Except Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />