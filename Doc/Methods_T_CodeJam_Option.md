# Option Methods
 _**\[This is preliminary documentation and is subject to change.\]**_

The <a href="T_CodeJam_Option">Option</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_Do__1">Do(T)</a></td><td>
Calls *someAction* if *option* has value, and *noneAction* otherwise.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_GetValueOrDefault__1">GetValueOrDefault(T)(IOption(T), T)</a></td><td>
Returns value of *option*, or *defaultValue* if *option* hasn't it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_GetValueOrDefault__2">GetValueOrDefault(T, TResult)(IOption(T), Func(IOption(T), TResult), Func(TResult))</a></td><td>
Calls *someSelector* if *option* has value, and *noneSelector* otherwise.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_None__1">None(T)</a></td><td>
Creates instance of <a href="T_CodeJam_Option">Option</a> without value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_Some__1">Some(T)</a></td><td>
Creates instance of <a href="T_CodeJam_Option">Option</a> with specified value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_SomeHasValue__1">SomeHasValue(T)(Nullable(T))</a></td><td>
Creates instance of <a href="T_CodeJam_Option">Option</a> with specified value, if *value* has value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_SomeHasValue__1_1">SomeHasValue(T)(T)</a></td><td>
Creates instance of <a href="T_CodeJam_Option">Option</a> with specified value, if value not null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_With__2">With(T, TResult)(Option(T), Func(T, TResult))</a></td><td>
Converts *option* value to another option with *selectFunc*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_With__2_1">With(T, TResult)(Option(T), Func(T, TResult), Func(TResult))</a></td><td>
Converts *option* value to another option with *selectFunc*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_With__2_2">With(T, TResult)(Option(T), Func(T, TResult), TResult)</a></td><td>
Converts *option* value to another option with *selectFunc*.</td></tr></table>&nbsp;
<a href="#option-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_CodeJam_Option">Option Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />