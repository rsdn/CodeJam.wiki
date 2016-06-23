# MapperBuilder(*TFrom*, *TTo*).FromMapping Method (Type, String, String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Defines member name mapping for source types.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public MapperBuilder<TFrom, TTo> FromMapping(
	Type type,
	string memberName,
	string mapName
)
```

**VB**<br />
``` VB
Public Function FromMapping ( 
	type As Type,
	memberName As String,
	mapName As String
) As MapperBuilder(Of TFrom, TTo)
```

**F#**<br />
``` F#
member FromMapping : 
        type : Type * 
        memberName : string * 
        mapName : string -> MapperBuilder<'TFrom, 'TTo> 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to map.</dd><dt>memberName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Type member name.</dd><dt>mapName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Mapping name.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder</a>(<a href="T_CodeJam_Mapping_MapperBuilder_2">*TFrom*</a>, <a href="T_CodeJam_Mapping_MapperBuilder_2">*TTo*</a>)<br />Returns this mapper.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="Overload_CodeJam_Mapping_MapperBuilder_2_FromMapping">FromMapping Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />