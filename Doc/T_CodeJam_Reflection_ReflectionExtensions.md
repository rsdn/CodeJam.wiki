# ReflectionExtensions Class
 

Reflection extension methods.

Reflection extension methods.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Reflection.ReflectionExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class ReflectionExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class ReflectionExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type ReflectionExtensions =  class end
```

The ReflectionExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_CreateInstance">CreateInstance</a></td><td>
Creates instance of *type* with specified *parameters*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetDefaultConstructor">GetDefaultConstructor</a></td><td>
Returns default constructor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetDelegateParams">GetDelegateParams</a></td><td>
Returns delegate parameter infos.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetItemType">GetItemType</a></td><td>
Gets a value indicating whether the current <i>Type</i> encompasses or refers to another type; that is, whether the provided Type is an array, a pointer, or is passed by reference.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetMemberType">GetMemberType</a></td><td>
Gets the type of this member.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetMetadataAttributes__1">GetMetadataAttributes(TAttribute)(ICustomAttributeProvider)</a></td><td>
Performs search for metadata attributes. The search is performed in the following order: * member attributes, base implementation attributes (if the *attributeProvider* is member of the type) * type attributes, base type attributes (if the *attributeProvider* is type or member of the type) * container type attributes (if the type is nested type) * assembly attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetMetadataAttributes__1_1">GetMetadataAttributes(TAttribute)(ICustomAttributeProvider, Boolean)</a></td><td>
Performs search for metadata attributes. If the *thisLevelOnly* is `true`, the search is performed in the following order: * member attributes, base implementation attributes (if the *attributeProvider* is member of the type) * type attributes, base type attributes (if the *attributeProvider* is type or member of the type) * container type attributes (if the type is nested type) * assembly attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetModulePath">GetModulePath</a></td><td>
Returns path to the *module* file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetShortAssemblyQualifiedName">GetShortAssemblyQualifiedName</a></td><td>
Gets the short form of assembly qualified type name (without assembly version or assembly key).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsAnonymous">IsAnonymous</a></td><td>
Checks if *type* is an anonymous type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsInstantiable">IsInstantiable</a></td><td>
Gets a value indicating whether the *type* can be instantiated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsInteger">IsInteger</a></td><td>
Checks if *type* is integer type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsNullable">IsNullable</a></td><td>
Gets a value indicating whether the *type* is Nullable<> type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsNullableEnum">IsNullableEnum</a></td><td>
Checks if *type* is nullable enum type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsNullableInteger">IsNullableInteger</a></td><td>
Checks if *type* is nullable integer type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsNullableNumeric">IsNullableNumeric</a></td><td>
Checks if *type* is nullable numeric type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsNumeric">IsNumeric</a></td><td>
Checks if *type* is numeric type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsStatic">IsStatic</a></td><td>
Gets a value indicating whether the *type* is declared static.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsSubClass">IsSubClass</a></td><td>
Determines whether the *type* derives from the specified *check*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_ToEnumUnderlying">ToEnumUnderlying</a></td><td>
Returns the underlying type argument of the specified enum type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_ToNullableUnderlying">ToNullableUnderlying</a></td><td>
Returns the underlying type argument of the specified nullable type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_ToUnderlying">ToUnderlying</a></td><td>
Returns the underlying type argument of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_TryGetMetadataAttribute__1">TryGetMetadataAttribute(TAttribute)(ICustomAttributeProvider)</a></td><td>
Performs search for metadata attribute. The search is performed in the following order * member attributes, base implementation attributes (if the *attributeProvider* is member of the type) * type attributes, base type attributes (if the *attributeProvider* is type or member of the type) * container type attributes (if the type is nested type) * assembly attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_TryGetMetadataAttribute__1_1">TryGetMetadataAttribute(TAttribute)(ICustomAttributeProvider, Boolean)</a></td><td>
Performs search for metadata attribute. If the *thisLevelOnly* is `true`, the search is performed in the following order: * member attributes, base implementation attributes (if the *attributeProvider* is member of the type) * type attributes, base type attributes (if the *attributeProvider* is type or member of the type) * container type attributes (if the type is nested type) * assembly attributes.</td></tr></table>&nbsp;
<a href="#reflectionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />