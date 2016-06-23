# IMapperBuilder Interface
 _**\[This is preliminary documentation and is subject to change.\]**_

Builds a mapper that maps an object of <i>TFrom</i> type to an object of <i>TTo</i> type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface IMapperBuilder
```

**VB**<br />
``` VB
Public Interface IMapperBuilder
```

**F#**<br />
``` F#
type IMapperBuilder =  interface end
```

The IMapperBuilder type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_IMapperBuilder_DeepCopy">DeepCopy</a></td><td>
If true, performs deep copy. if default (null), the <a href="M_CodeJam_Mapping_IMapperBuilder_GetMapperLambdaExpressionEx">GetMapperLambdaExpressionEx()</a> method does not do deep copy, however the <a href="M_CodeJam_Mapping_IMapperBuilder_GetMapperLambdaExpression">GetMapperLambdaExpression()</a> method does.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_IMapperBuilder_FromMappingDictionary">FromMappingDictionary</a></td><td>
Defines member name mapping for source types.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_IMapperBuilder_FromType">FromType</a></td><td>
Type to map from.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_IMapperBuilder_MappingSchema">MappingSchema</a></td><td>
Mapping schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_IMapperBuilder_MemberFilter">MemberFilter</a></td><td>
Filters target members to map.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_IMapperBuilder_MemberMappers">MemberMappers</a></td><td>
Member mappers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_IMapperBuilder_ProcessCrossReferences">ProcessCrossReferences</a></td><td>
If true, processes object cross references. if default (null), the <a href="M_CodeJam_Mapping_IMapperBuilder_GetMapperLambdaExpressionEx">GetMapperLambdaExpressionEx()</a> method does not process cross references, however the <a href="M_CodeJam_Mapping_IMapperBuilder_GetMapperLambdaExpression">GetMapperLambdaExpression()</a> method does.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_IMapperBuilder_ToMappingDictionary">ToMappingDictionary</a></td><td>
Defines member name mapping for destination types.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_IMapperBuilder_ToType">ToType</a></td><td>
Type to map to.</td></tr></table>&nbsp;
<a href="#imapperbuilder-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_IMapperBuilder_GetMapperLambdaExpression">GetMapperLambdaExpression</a></td><td>
Returns a mapper expression to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_IMapperBuilder_GetMapperLambdaExpressionEx">GetMapperLambdaExpressionEx</a></td><td>
Returns a mapper expression to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type. Returned expression is compatible to IQueriable.</td></tr></table>&nbsp;
<a href="#imapperbuilder-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />