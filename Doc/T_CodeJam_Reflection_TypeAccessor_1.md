# TypeAccessor(*T*) Class
 

Provides fast access to type and its members.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_CodeJam_Reflection_TypeAccessor">CodeJam.Reflection.TypeAccessor</a><br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.Reflection.TypeAccessor(T)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class TypeAccessor<T> : TypeAccessor

```

**VB**<br />
``` VB
Public Class TypeAccessor(Of T)
	Inherits TypeAccessor
```

**F#**<br />
``` F#
type TypeAccessor<'T> =  
    class
        inherit TypeAccessor
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:CodeJam.Reflection.TypeAccessor`1"\]</dd></dl>&nbsp;
The TypeAccessor(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Reflection_TypeAccessor_1_CreateInstanceExpression">CreateInstanceExpression</a></td><td>
Returns create instance expression.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Reflection_TypeAccessor_Item">Item(Int32)</a></td><td>
Returns <a href="T_CodeJam_Reflection_MemberAccessor">MemberAccessor</a> by index.
 (Inherited from <a href="T_CodeJam_Reflection_TypeAccessor">TypeAccessor</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Reflection_TypeAccessor_Item_1">Item(String)</a></td><td>
Returns <a href="T_CodeJam_Reflection_MemberAccessor">MemberAccessor</a> by its name.
 (Inherited from <a href="T_CodeJam_Reflection_TypeAccessor">TypeAccessor</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Reflection_TypeAccessor_Members">Members</a></td><td>
Type members.
 (Inherited from <a href="T_CodeJam_Reflection_TypeAccessor">TypeAccessor</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Reflection_TypeAccessor_1_Type">Type</a></td><td>
Type to access.
 (Overrides <a href="P_CodeJam_Reflection_TypeAccessor_Type">TypeAccessor.Type</a>.)</td></tr></table>&nbsp;
<a href="#typeaccessor(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Reflection_TypeAccessor_AddMember">AddMember</a></td><td>
Adds <a href="T_CodeJam_Reflection_MemberAccessor">MemberAccessor</a>.
 (Inherited from <a href="T_CodeJam_Reflection_TypeAccessor">TypeAccessor</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Reflection_TypeAccessor_1_Create">Create</a></td><td>
Creates an instance of <a href="T_CodeJam_Reflection_TypeAccessor">TypeAccessor</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Reflection_TypeAccessor_1_CreateInstance">CreateInstance</a></td><td>
Creates an instance of <a href="T_CodeJam_Reflection_TypeAccessor">TypeAccessor</a>.
 (Overrides <a href="M_CodeJam_Reflection_TypeAccessor_CreateInstance">TypeAccessor.CreateInstance()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_TypeAccessor_1_GetAccessor">GetAccessor</a></td><td>
Creates an instance of TypeAccessor(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#typeaccessor(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />