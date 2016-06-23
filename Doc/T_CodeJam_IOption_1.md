# IOption(*T*) Interface
 _**\[This is preliminary documentation and is subject to change.\]**_

<a href="T_CodeJam_Option_1">Option(T)</a> and <a href="T_CodeJam_ValueOption_1">ValueOption(T)</a> common interface.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface IOption<out T>

```

**VB**<br />
``` VB
Public Interface IOption(Of Out T)
```

**F#**<br />
``` F#
type IOption<'T> =  interface end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of optional value</dd></dl>&nbsp;
The IOption(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_IOption_1_HasValue">HasValue</a></td><td>
Gets a value indicating whether the current object has a value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_IOption_1_Value">Value</a></td><td>
Gets the value of the current object.</td></tr></table>&nbsp;
<a href="#ioption(*t*)-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_Do__1">Do(T)</a></td><td>
Calls *someAction* if *option* has value, and *noneAction* otherwise.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_GetValueOrDefault__1">GetValueOrDefault(T)(T)</a></td><td>Overloaded.  
Returns value of *option*, or *defaultValue* if *option* hasn't it.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_GetValueOrDefault__2">GetValueOrDefault(T, TResult)(Func(IOption(T), TResult), Func(TResult))</a></td><td>Overloaded.  
Calls *someSelector* if *option* has value, and *noneSelector* otherwise.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr></table>&nbsp;
<a href="#ioption(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />