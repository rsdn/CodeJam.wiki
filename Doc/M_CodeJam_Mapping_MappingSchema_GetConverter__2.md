# MappingSchema.GetConverter(*TFrom*, *TTo*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns converter from a value of type <i>TFrom</i> to <i>TTo</i>.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Func<TFrom, TTo> GetConverter<TFrom, TTo>()

```

**VB**<br />
``` VB
Public Function GetConverter(Of TFrom, TTo) As Func(Of TFrom, TTo)
```

**F#**<br />
``` F#
member GetConverter : unit -> Func<'TFrom, 'TTo> 

```


#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd>Type to convert from.</dd><dt>TTo</dt><dd>Type to convert to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TFrom*, *TTo*)<br />Convert function.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />