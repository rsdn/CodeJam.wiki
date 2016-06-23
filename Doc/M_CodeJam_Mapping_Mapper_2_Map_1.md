# Mapper(*TFrom*, *TTo*).Map Method (*TFrom*, *TTo*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public TTo Map(
	TFrom source,
	TTo destination
)
```

**VB**<br />
``` VB
Public Function Map ( 
	source As TFrom,
	destination As TTo
) As TTo
```

**F#**<br />
``` F#
member Map : 
        source : 'TFrom * 
        destination : 'TTo -> 'TTo 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_CodeJam_Mapping_Mapper_2">*TFrom*</a><br />Object to map.</dd><dt>destination</dt><dd>Type: <a href="T_CodeJam_Mapping_Mapper_2">*TTo*</a><br />Destination object.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Mapping_Mapper_2">*TTo*</a><br />Destination object.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_Mapper_2">Mapper(TFrom, TTo) Class</a><br /><a href="Overload_CodeJam_Mapping_Mapper_2_Map">Map Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />