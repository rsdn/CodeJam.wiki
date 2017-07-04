# MappingSchema Class
 

Providers object / value mapping support.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Mapping.MappingSchema<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class MappingSchema
```

**VB**<br />
``` VB
Public Class MappingSchema
```

**F#**<br />
``` F#
type MappingSchema =  class end
```

The MappingSchema type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema__ctor">MappingSchema()</a></td><td>
Create an instance of .</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema__ctor_2">MappingSchema(String)</a></td><td>
Create an instance of .</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema__ctor_1">MappingSchema(MappingSchema[])</a></td><td>
Create an instance of .</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema__ctor_3">MappingSchema(String, MappingSchema[])</a></td><td>
Create an instance of .</td></tr></table>&nbsp;
<a href="#mappingschema-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MappingSchema_ConfigurationID">ConfigurationID</a></td><td>
Gets configuration ID.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MappingSchema_ConfigurationList">ConfigurationList</a></td><td>
Configuration list.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MappingSchema_IsStructIsScalarType">IsStructIsScalarType</a></td><td><i>true</i> if value type is considered as scalar type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Mapping_MappingSchema_MetadataReader">MetadataReader</a></td><td>
Gets or sets metadata reader.</td></tr></table>&nbsp;
<a href="#mappingschema-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_AddMetadataReader">AddMetadataReader</a></td><td>
Adds metadata reader.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_AddScalarType">AddScalarType</a></td><td>
Adds scalar type and its default value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_ChangeType">ChangeType</a></td><td>
Returns an object of a specified type whose value is equivalent to a specified object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_ChangeTypeTo__1">ChangeTypeTo(T)</a></td><td>
Returns an object of a specified type whose value is equivalent to a specified object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_EnumToValue">EnumToValue</a></td><td>
Converts enum to its map value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetAttribute__1">GetAttribute(T)(MemberInfo, Boolean)</a></td><td>
Returns custom attribute applied to provided type member.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetAttribute__1_2">GetAttribute(T)(Type, Boolean)</a></td><td>
Returns custom attribute applied to provided type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetAttribute__1_1">GetAttribute(T)(MemberInfo, Func(T, String), Boolean)</a></td><td>
Returns custom attribute applied to provided type member.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetAttribute__1_3">GetAttribute(T)(Type, Func(T, String), Boolean)</a></td><td>
Returns custom attribute applied to provided type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetAttributes__1">GetAttributes(T)(MemberInfo, Boolean)</a></td><td>
Returns custom attributes applied to provided type member.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetAttributes__1_2">GetAttributes(T)(Type, Boolean)</a></td><td>
Returns custom attributes applied to provided type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetAttributes__1_1">GetAttributes(T)(MemberInfo, Func(T, String), Boolean)</a></td><td>
Returns custom attributes applied to provided type member.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetAttributes__1_3">GetAttributes(T)(Type, Func(T, String), Boolean)</a></td><td>
Returns custom attributes applied to provided type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetConverter__2">GetConverter(TFrom, TTo)</a></td><td>
Returns converter from a value of type <i>TFrom</i> to <i>TTo</i>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetConvertExpression">GetConvertExpression(Type, Type, Boolean, Boolean)</a></td><td>
Returns an expression that converts a value of type <i>from</i> to <i>to</i>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetConvertExpression__2">GetConvertExpression(TFrom, TTo)()</a></td><td>
Returns an expression that converts a value of type <i>TFrom</i> to <i>TTo</i>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetDefaultValue">GetDefaultValue</a></td><td>
Gets default value for provided <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_GetMapValues">GetMapValues</a></td><td>
Returns mapping values for provided enum type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_IsScalarType">IsScalarType</a></td><td>
Returns <i>true</i> if provided type is considered as a scalar type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_SetConverter__2">SetConverter(TFrom, TTo)</a></td><td>
Adds a function expression that converts a value of type <i>fromType</i> to <i>toType</i>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_SetConvertExpression">SetConvertExpression(Type, Type, LambdaExpression, Boolean)</a></td><td>
Adds an expression that converts a value of type <i>fromType</i> to <i>toType</i>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_SetConvertExpression__2">SetConvertExpression(TFrom, TTo)(Expression(Func(TFrom, TTo)), Boolean)</a></td><td>
Adds an expression that converts a value of type <i>fromType</i> to <i>toType</i>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_SetConvertExpression__2_1">SetConvertExpression(TFrom, TTo)(Expression(Func(TFrom, TTo)), Expression(Func(TFrom, TTo)))</a></td><td>
Adds an expression that converts a value of type <i>fromType</i> to <i>toType</i>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_SetCultureInfo">SetCultureInfo</a></td><td>
Initializes culture specific converters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_SetDefaultValue">SetDefaultValue</a></td><td>
Sets default value for provided <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_SetScalarType">SetScalarType</a></td><td>
Sets an scalar type indicator scalar for provided type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Mapping_MappingSchema_TryGetConvertExpression">TryGetConvertExpression</a></td><td>
Returns an expression that converts a value of type <i>TFrom</i> to <i>TTo</i> or null.</td></tr></table>&nbsp;
<a href="#mappingschema-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Mapping_MappingSchema_Default">Default</a></td><td>
Default mapping schema.</td></tr></table>&nbsp;
<a href="#mappingschema-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />