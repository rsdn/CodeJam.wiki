# Option(*T*).None Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents an Option without value.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_CodeJam_Option_1">CodeJam.Option</a>(<a href="T_CodeJam_Option_1">*T*</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.Option(T).None<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class None : Option<T>
```

**VB**<br />
``` VB
Public Class None
	Inherits Option(Of T)
```

**F#**<br />
``` F#
type None =  
    class
        inherit Option<'T>
    end
```

The Option(T).None generic type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1_None__ctor">Option(T).None</a></td><td>
Initializes a new instance of the Option(T).None class</td></tr></table>&nbsp;
<a href="#option(*t*).none-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_HasValue">HasValue</a></td><td>
Gets a value indicating whether the current object has a value.
 (Inherited from <a href="T_CodeJam_Option_1">Option(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_IsNone">IsNone</a></td><td>
Gets a value indicating whether the current object does not have a value.
 (Inherited from <a href="T_CodeJam_Option_1">Option(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_IsSome">IsSome</a></td><td>
Gets a value indicating whether the current object has a value.
 (Inherited from <a href="T_CodeJam_Option_1">Option(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_Value">Value</a></td><td>
Gets the value of the current object.
 (Inherited from <a href="T_CodeJam_Option_1">Option(T)</a>.)</td></tr></table>&nbsp;
<a href="#option(*t*).none-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1_Equals_1">Equals(Object)</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="T_CodeJam_Option_1">Option(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1_Equals">Equals(Option(T))</a></td><td>
Indicates whether the current object is equal to another object of the same type.
 (Inherited from <a href="T_CodeJam_Option_1">Option(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1_None_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="M_CodeJam_Option_1_GetHashCode">Option(T).GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1_ToString">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="T_CodeJam_Option_1">Option(T)</a>.)</td></tr></table>&nbsp;
<a href="#option(*t*).none-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_With__2">With(T, TResult)(Func(T, TResult))</a></td><td>Overloaded.  
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_With__2_2">With(T, TResult)(Func(T, TResult), TResult)</a></td><td>Overloaded.  
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_With__2_1">With(T, TResult)(Func(T, TResult), Func(TResult))</a></td><td>Overloaded.  
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr></table>&nbsp;
<a href="#option(*t*).none-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />