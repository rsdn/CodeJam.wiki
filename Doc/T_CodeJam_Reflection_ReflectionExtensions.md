# ReflectionExtensions Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Reflection extension methods.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Reflection.ReflectionExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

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
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetAssemblyDirectory">GetAssemblyDirectory</a></td><td>
Returns directory part of path to assembly *asm* file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetAssemblyPath">GetAssemblyPath</a></td><td>
Returns path to assembly *asm* file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetCustomAttribute__1">GetCustomAttribute(T)</a></td><td>
Returns custom attribute defined on this *member*, identified by type *T*, or null if there are no custom attribute of that type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetCustomAttributes__1">GetCustomAttributes(T)</a></td><td>
Returns an array of custom attributes defined on this *member*, identified by type *T*, or empty array if there are no custom attribute of that type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_GetRequiredResourceStream">GetRequiredResourceStream</a></td><td>
Loads the specified manifest resource from this assembly, and checks if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_HasCustomAttribute">HasCustomAttribute(ICustomAttributeProvider, Type, Boolean)</a></td><td>
Returns true if at least one attribute of type *attrType* specified in *member* exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_HasCustomAttribute_1">HasCustomAttribute(ICustomAttributeProvider, Type, Func(Attribute, Boolean), Boolean)</a></td><td>
Returns true if at least one attribute of type *attrType* specified in *member* corresponds to *predicate*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_HasCustomAttribute__1">HasCustomAttribute(T)(ICustomAttributeProvider, Boolean)</a></td><td>
Returns true if at least one attribute of type *T* specified in *member* exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_HasCustomAttribute__1_1">HasCustomAttribute(T)(ICustomAttributeProvider, Func(T, Boolean), Boolean)</a></td><td>
Returns true if at least one attribute of type *T* specified in *member* corresponds to *predicate*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsInstantiableType">IsInstantiableType</a></td><td>
Gets a value indicating whether the *type* can be instantiated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsStatic">IsStatic</a></td><td>
Gets a value indicating whether the *type* is declared static.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_IsSubClass">IsSubClass</a></td><td>
Determines whether the *type* derives from the specified *check*.</td></tr></table>&nbsp;
<a href="#reflectionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />