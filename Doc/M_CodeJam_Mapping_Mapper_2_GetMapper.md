# Mapper(*TFrom*, *TTo*).GetMapper Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Func<TFrom, TTo, IDictionary<Object, Object>, TTo> GetMapper()
```

**VB**<br />
``` VB
Public Function GetMapper As Func(Of TFrom, TTo, IDictionary(Of Object, Object), TTo)
```

**F#**<br />
``` F#
member GetMapper : unit -> Func<'TFrom, 'TTo, IDictionary<Object, Object>, 'TTo> 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549430" target="_blank">Func</a>(<a href="T_CodeJam_Mapping_Mapper_2">*TFrom*</a>, <a href="T_CodeJam_Mapping_Mapper_2">*TTo*</a>, <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>), <a href="T_CodeJam_Mapping_Mapper_2">*TTo*</a>)<br />Mapping expression.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_Mapper_2">Mapper(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />