# MapperBuilder(*TFrom*, *TTo*) Class
 

Builds a mapper that maps an object of <i>TFrom</i> type to an object of <i>TTo</i> type.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Mapping.MapperBuilder(TFrom, TTo)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class MapperBuilder<TFrom, TTo> : IMapperBuilder

```

**VB**<br />
``` VB
Public Class MapperBuilder(Of TFrom, TTo)
	Implements IMapperBuilder
```

**F#**<br />
``` F#
type MapperBuilder<'TFrom, 'TTo> =  
    class
        interface IMapperBuilder
    end
```


#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd>Type to map from.</dd><dt>TTo</dt><dd>Type to map to.</dd></dl>&nbsp;
The MapperBuilder(TFrom, TTo) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2__ctor">MapperBuilder(TFrom, TTo)</a></td><td>
Initializes a new instance of the MapperBuilder(TFrom, TTo) class</td></tr></table>&nbsp;
<a href="#mapperbuilder(*tfrom*,-*tto*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MapperBuilder_2_DeepCopy">DeepCopy</a></td><td>
If true, performs deep copy. if default (null), the <a href="M_CodeJam_Mapping_MapperBuilder_2_GetMapperExpressionEx">GetMapperExpressionEx()</a> method does not do deep copy, however the <a href="M_CodeJam_Mapping_MapperBuilder_2_GetMapperExpression">GetMapperExpression()</a> method does.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MapperBuilder_2_FromMappingDictionary">FromMappingDictionary</a></td><td>
Defines member name mapping for source types.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MapperBuilder_2_FromType">FromType</a></td><td>
Type to map from.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MapperBuilder_2_MappingSchema">MappingSchema</a></td><td>
Mapping schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MapperBuilder_2_MemberFilter">MemberFilter</a></td><td>
Filters target members to map.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MapperBuilder_2_MemberMappers">MemberMappers</a></td><td>
Member mappers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MapperBuilder_2_ProcessCrossReferences">ProcessCrossReferences</a></td><td>
If true, processes object cross references. if default (null), the <a href="M_CodeJam_Mapping_MapperBuilder_2_GetMapperExpressionEx">GetMapperExpressionEx()</a> method does not process cross references, however the <a href="M_CodeJam_Mapping_MapperBuilder_2_GetMapperExpression">GetMapperExpression()</a> method does.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MapperBuilder_2_ToMappingDictionary">ToMappingDictionary</a></td><td>
Defines member name mapping for destination types.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MapperBuilder_2_ToType">ToType</a></td><td>
Type to map to.</td></tr></table>&nbsp;
<a href="#mapperbuilder(*tfrom*,-*tto*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_FromMapping">FromMapping(IReadOnlyDictionary(String, String))</a></td><td>
Defines member name mapping for source types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_FromMapping_1">FromMapping(String, String)</a></td><td>
Defines member name mapping for source types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_FromMapping_2">FromMapping(Type, IReadOnlyDictionary(String, String))</a></td><td>
Defines member name mapping for source types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_FromMapping_3">FromMapping(Type, String, String)</a></td><td>
Defines member name mapping for source types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_FromMapping__1">FromMapping(T)(IReadOnlyDictionary(String, String))</a></td><td>
Defines member name mapping for source types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_FromMapping__1_1">FromMapping(T)(String, String)</a></td><td>
Defines member name mapping for source types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_GetMapper">GetMapper</a></td><td>
Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_GetMapperExpression">GetMapperExpression</a></td><td>
Returns a mapper expression to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_GetMapperExpressionEx">GetMapperExpressionEx</a></td><td>
Returns a mapper expression to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type. Returned expression is compatible to IQueriable.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_MapMember__1">MapMember(T)</a></td><td>
Adds member mapper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_Mapping">Mapping(IReadOnlyDictionary(String, String))</a></td><td>
Defines member name mapping for source and destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_Mapping_1">Mapping(String, String)</a></td><td>
Defines member name mapping for source and destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_Mapping_2">Mapping(Type, IReadOnlyDictionary(String, String))</a></td><td>
Defines member name mapping for source and destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_Mapping_3">Mapping(Type, String, String)</a></td><td>
Defines member name mapping for source and destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_Mapping__1">Mapping(T)(IReadOnlyDictionary(String, String))</a></td><td>
Defines member name mapping for source and destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_Mapping__1_1">Mapping(T)(String, String)</a></td><td>
Defines member name mapping for source and destination types.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_SetDeepCopy">SetDeepCopy</a></td><td>
If true, performs deep copy.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_SetMappingSchema">SetMappingSchema</a></td><td>
Sets mapping schema.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_SetMemberFilter">SetMemberFilter</a></td><td>
Adds a predicate to filter target members to map.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_SetProcessCrossReferences">SetProcessCrossReferences</a></td><td>
If true, processes object cross references.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_ToMapping">ToMapping(IReadOnlyDictionary(String, String))</a></td><td>
Defines member name mapping for destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_ToMapping_1">ToMapping(String, String)</a></td><td>
Defines member name mapping for destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_ToMapping_2">ToMapping(Type, IReadOnlyDictionary(String, String))</a></td><td>
Defines member name mapping for destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_ToMapping_3">ToMapping(Type, String, String)</a></td><td>
Defines member name mapping for destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_ToMapping__1">ToMapping(T)(IReadOnlyDictionary(String, String))</a></td><td>
Defines member name mapping for destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MapperBuilder_2_ToMapping__1_1">ToMapping(T)(String, String)</a></td><td>
Defines member name mapping for destination types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#mapperbuilder(*tfrom*,-*tto*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />