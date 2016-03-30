# Option(*T*) Structure
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents a value type that can be assigned null.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public struct Option<T>

```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public Structure Option(Of T)
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<PublicAPIAttribute>]
type Option<'T> =  struct end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>&nbsp;
The Option(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Option_1__ctor">Option(T)</a></td><td>
Initializes a new instance to the specified value.</td></tr></table>&nbsp;
<a href="#option(*t*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_HasValue">HasValue</a></td><td>
Gets a value indicating whether the current object has a value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Option_1_Value">Value</a></td><td>
Gets the value of the current object.</td></tr></table>&nbsp;
<a href="#option(*t*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#option(*t*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_1_op_Implicit">Implicit(T to Option(T))</a></td><td>
Creates a new object initialized to a specified value.</td></tr></table>&nbsp;
<a href="#option(*t*)-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_OptionExtensions_GetValueOrDefault__1">GetValueOrDefault(T)</a></td><td>
Returns value of *option*, or *defaultValue* if *option* hasn't it.
 (Defined by <a href="T_CodeJam_OptionExtensions">OptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_OptionExtensions_Map__2">Map(T, TResult)</a></td><td>
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_OptionExtensions">OptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_OptionExtensions_Match__1">Match(T)(Action(Option(T)), Action)</a></td><td>Overloaded.  
Calls *someAction* if *option* has value, and *noneAction* otherwise.
 (Defined by <a href="T_CodeJam_OptionExtensions">OptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_OptionExtensions_Match__2">Match(T, TResult)(Func(Option(T), TResult), Func(TResult))</a></td><td>Overloaded.  
Calls *someFunc* if *option* has value, and *noneFunc* otherwise.
 (Defined by <a href="T_CodeJam_OptionExtensions">OptionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#option(*t*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />