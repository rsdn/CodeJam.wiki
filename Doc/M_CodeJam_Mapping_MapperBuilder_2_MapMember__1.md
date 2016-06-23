# MapperBuilder(*TFrom*, *TTo*).MapMember(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds member mapper.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public MapperBuilder<TFrom, TTo> MapMember<T>(
	Expression<Func<TTo, T>> toMember,
	Expression<Func<TFrom, T>> setter
)

```

**VB**<br />
``` VB
Public Function MapMember(Of T) ( 
	toMember As Expression(Of Func(Of TTo, T)),
	setter As Expression(Of Func(Of TFrom, T))
) As MapperBuilder(Of TFrom, TTo)
```

**F#**<br />
``` F#
member MapMember : 
        toMember : Expression<Func<'TTo, 'T>> * 
        setter : Expression<Func<'TFrom, 'T>> -> MapperBuilder<'TFrom, 'TTo> 

```


#### Parameters
&nbsp;<dl><dt>toMember</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Mapping_MapperBuilder_2">*TTo*</a>, *T*))<br />Expression that returns a member to map.</dd><dt>setter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Mapping_MapperBuilder_2">*TFrom*</a>, *T*))<br />Expression to set the member.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of the member to map.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder</a>(<a href="T_CodeJam_Mapping_MapperBuilder_2">*TFrom*</a>, <a href="T_CodeJam_Mapping_MapperBuilder_2">*TTo*</a>)<br />Returns this mapper.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />