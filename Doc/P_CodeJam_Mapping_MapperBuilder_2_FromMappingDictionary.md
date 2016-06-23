# MapperBuilder(*TFrom*, *TTo*).FromMappingDictionary Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Defines member name mapping for source types.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Dictionary<Type, Dictionary<string, string>> FromMappingDictionary { get; set; }
```

**VB**<br />
``` VB
Public Property FromMappingDictionary As Dictionary(Of Type, Dictionary(Of String, String))
	Get
	Set
```

**F#**<br />
``` F#
abstract FromMappingDictionary : Dictionary<Type, Dictionary<string, string>> with get, set
override FromMappingDictionary : Dictionary<Type, Dictionary<string, string>> with get, set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>))

#### Implements
<a href="P_CodeJam_Mapping_IMapperBuilder_FromMappingDictionary">IMapperBuilder.FromMappingDictionary</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />