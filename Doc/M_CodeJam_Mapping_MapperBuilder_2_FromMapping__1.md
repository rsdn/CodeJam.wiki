# MapperBuilder(*TFrom*, *TTo*).FromMapping(*T*) Method (IReadOnlyDictionary(String, String))
 _**\[This is preliminary documentation and is subject to change.\]**_

Defines member name mapping for source types.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public MapperBuilder<TFrom, TTo> FromMapping<T>(
	IReadOnlyDictionary<string, string> mapping
)

```

**VB**<br />
``` VB
Public Function FromMapping(Of T) ( 
	mapping As IReadOnlyDictionary(Of String, String)
) As MapperBuilder(Of TFrom, TTo)
```

**F#**<br />
``` F#
member FromMapping : 
        mapping : IReadOnlyDictionary<string, string> -> MapperBuilder<'TFrom, 'TTo> 

```


#### Parameters
&nbsp;<dl><dt>mapping</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh136548" target="_blank">System.Collections.Generic.IReadOnlyDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Mapping parameters.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type to map.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder</a>(<a href="T_CodeJam_Mapping_MapperBuilder_2">*TFrom*</a>, <a href="T_CodeJam_Mapping_MapperBuilder_2">*TTo*</a>)<br />Returns this mapper.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="Overload_CodeJam_Mapping_MapperBuilder_2_FromMapping">FromMapping Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />