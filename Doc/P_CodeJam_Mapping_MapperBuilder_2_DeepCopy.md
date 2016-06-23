# MapperBuilder(*TFrom*, *TTo*).DeepCopy Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

If true, performs deep copy. if default (null), the <a href="M_CodeJam_Mapping_MapperBuilder_2_GetMapperExpressionEx">GetMapperExpressionEx()</a> method does not do deep copy, however the <a href="M_CodeJam_Mapping_MapperBuilder_2_GetMapperExpression">GetMapperExpression()</a> method does.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Nullable<bool> DeepCopy { get; set; }
```

**VB**<br />
``` VB
Public Property DeepCopy As Nullable(Of Boolean)
	Get
	Set
```

**F#**<br />
``` F#
abstract DeepCopy : Nullable<bool> with get, set
override DeepCopy : Nullable<bool> with get, set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)

#### Implements
<a href="P_CodeJam_Mapping_IMapperBuilder_DeepCopy">IMapperBuilder.DeepCopy</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />