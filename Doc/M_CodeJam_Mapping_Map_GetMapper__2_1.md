# Map.GetMapper(*TFrom*, *TTo*) Method (Func(MapperBuilder(*TFrom*, *TTo*), MapperBuilder(*TFrom*, *TTo*)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Mapper<TFrom, TTo> GetMapper<TFrom, TTo>(
	Func<MapperBuilder<TFrom, TTo>, MapperBuilder<TFrom, TTo>> setter
)

```

**VB**<br />
``` VB
Public Shared Function GetMapper(Of TFrom, TTo) ( 
	setter As Func(Of MapperBuilder(Of TFrom, TTo), MapperBuilder(Of TFrom, TTo))
) As Mapper(Of TFrom, TTo)
```

**F#**<br />
``` F#
static member GetMapper : 
        setter : Func<MapperBuilder<'TFrom, 'TTo>, MapperBuilder<'TFrom, 'TTo>> -> Mapper<'TFrom, 'TTo> 

```


#### Parameters
&nbsp;<dl><dt>setter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder</a>(*TFrom*, *TTo*), <a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder</a>(*TFrom*, *TTo*))<br />\[Missing <param name="setter"/> documentation for "M:CodeJam.Mapping.Map.GetMapper``2(System.Func{CodeJam.Mapping.MapperBuilder{``0,``1},CodeJam.Mapping.MapperBuilder{``0,``1}})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd>Type to map from.</dd><dt>TTo</dt><dd>Type to map to.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Mapping_Mapper_2">Mapper</a>(*TFrom*, *TTo*)<br />Mapping expression.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_Map">Map Class</a><br /><a href="Overload_CodeJam_Mapping_Map_GetMapper">GetMapper Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />