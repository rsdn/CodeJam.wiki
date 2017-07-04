# Option(*T*) Class
 

Represents an optional value.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Option(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_Option_1_None">CodeJam.Option(T).None</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_Option_1_Some">CodeJam.Option(T).Some</a><br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class Option<T> : IOption<T>, 
	IEquatable<Option<T>>

```

**VB**<br />
``` VB
Public MustInherit Class Option(Of T)
	Implements IOption(Of T), IEquatable(Of Option(Of T))
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type Option<'T> =  
    class
        interface IOption<'T>
        interface IEquatable<Option<'T>>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>&nbsp;
The Option(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Option_1__ctor">Option(T)</a></td><td>
Initializes a new instance of the Option(T) class</td></tr></table>&nbsp;
<a href="#option(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_HasValue">HasValue</a></td><td>
Gets a value indicating whether the current object has a value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_IsNone">IsNone</a></td><td>
Gets a value indicating whether the current object does not have a value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_IsSome">IsSome</a></td><td>
Gets a value indicating whether the current object has a value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_Value">Value</a></td><td>
Gets the value of the current object.</td></tr></table>&nbsp;
<a href="#option(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1_Equals_1">Equals(Object)</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1_Equals">Equals(Option(T))</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1_ToString">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#option(*t*)-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_1_op_Equality">Equality</a></td><td>
Equality operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_1_op_Explicit">Explicit(Option(T) to T)</a></td><td>
Extracts value from *option*</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_1_op_Implicit">Implicit(T to Option(T))</a></td><td>
Creates a new object initialized to a specified value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_1_op_Inequality">Inequality</a></td><td>
Unequality operator.</td></tr></table>&nbsp;
<a href="#option(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_Do__1">Do(T)</a></td><td>
Calls *someAction* if *option* has value, and *noneAction* otherwise.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_GetValueOrDefault__1">GetValueOrDefault(T)(T)</a></td><td>Overloaded.  
Returns value of *option*, or *defaultValue* if *option* hasn't it.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_GetValueOrDefault__2">GetValueOrDefault(T, TResult)(Func(IOption(T), TResult), Func(TResult))</a></td><td>Overloaded.  
Calls *someSelector* if *option* has value, and *noneSelector* otherwise.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_With__2">With(T, TResult)(Func(T, TResult))</a></td><td>Overloaded.  
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_With__2_2">With(T, TResult)(Func(T, TResult), TResult)</a></td><td>Overloaded.  
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_With__2_1">With(T, TResult)(Func(T, TResult), Func(TResult))</a></td><td>Overloaded.  
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr></table>&nbsp;
<a href="#option(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />