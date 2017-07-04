# MapperBuilder(*TFrom*, *TTo*).MemberMappers Property 
 

Member mappers.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public List<(LambdaExpression , LambdaExpression , , , T1 , T2 ,  ,  )> MemberMappers { get; set; }
```

**VB**<br />
``` VB
Public Property MemberMappers As List(Of ( As LambdaExpression,  As LambdaExpression, , ,  As T1,  As T2,  As ,  As ))
	Get
	Set
```

**F#**<br />
``` F#
abstract MemberMappers : List<ValueTuple<LambdaExpression, LambdaExpression>> with get, set
override MemberMappers : List<ValueTuple<LambdaExpression, LambdaExpression>> with get, set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="http://msdn2.microsoft.com/en-us/library/mt744804" target="_blank">ValueTuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">LambdaExpression</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">LambdaExpression</a>))

#### Implements
<a href="P_CodeJam_Mapping_IMapperBuilder_MemberMappers">IMapperBuilder.MemberMappers</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />