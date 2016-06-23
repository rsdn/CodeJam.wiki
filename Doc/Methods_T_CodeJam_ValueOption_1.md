# ValueOption(*T*) Methods
 _**\[This is preliminary documentation and is subject to change.\]**_

The <a href="T_CodeJam_ValueOption_1">ValueOption(T)</a> generic type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ValueOption_1_Equals_1">Equals(Object)</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ValueOption_1_Equals">Equals(ValueOption(T))</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ValueOption_1_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ValueOption_1_ToString">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#valueoption(*t*)-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_Do__1">Do(T)</a></td><td>
Calls *someAction* if *option* has value, and *noneAction* otherwise.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_GetValueOrDefault__1">GetValueOrDefault(T)(T)</a></td><td>Overloaded.  
Returns value of *option*, or *defaultValue* if *option* hasn't it.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Option_GetValueOrDefault__2">GetValueOrDefault(T, TResult)(Func(IOption(T), TResult), Func(TResult))</a></td><td>Overloaded.  
Calls *someSelector* if *option* has value, and *noneSelector* otherwise.
 (Defined by <a href="T_CodeJam_Option">Option</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_ValueOption_With__2">With(T, TResult)(Func(T, TResult))</a></td><td>Overloaded.  
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_ValueOption">ValueOption</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_ValueOption_With__2_2">With(T, TResult)(Func(T, TResult), TResult)</a></td><td>Overloaded.  
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_ValueOption">ValueOption</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_ValueOption_With__2_1">With(T, TResult)(Func(T, TResult), Func(TResult))</a></td><td>Overloaded.  
Converts *option* value to another option with *selectFunc*.
 (Defined by <a href="T_CodeJam_ValueOption">ValueOption</a>.)</td></tr></table>&nbsp;
<a href="#valueoption(*t*)-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_CodeJam_ValueOption_1">ValueOption(T) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />