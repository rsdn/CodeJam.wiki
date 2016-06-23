# Mapper(*TFrom*, *TTo*).GetMapperEx Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Func<TFrom, TTo> GetMapperEx()
```

**VB**<br />
``` VB
Public Function GetMapperEx As Func(Of TFrom, TTo)
```

**F#**<br />
``` F#
member GetMapperEx : unit -> Func<'TFrom, 'TTo> 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Mapping_Mapper_2">*TFrom*</a>, <a href="T_CodeJam_Mapping_Mapper_2">*TTo*</a>)<br />Mapping expression.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_Mapper_2">Mapper(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />