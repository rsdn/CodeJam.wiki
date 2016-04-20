# Option Methods
 _**\[This is preliminary documentation and is subject to change.\]**_

The <a href="T_CodeJam_Option">Option</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_Create__1">Create(T)</a></td><td>
Create instance of <a href="T_CodeJam_Option_1">Option(T)</a></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_GetValueOrDefault__1">GetValueOrDefault(T)</a></td><td>
Returns value of *option*, or *defaultValue* if *option* hasn't it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_Map__2">Map(T, TResult)</a></td><td>
Converts *option* value to another option with *selectFunc*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_Match__1">Match(T)(Option(T), Action(Option(T)), Action)</a></td><td>
Calls *someAction* if *option* has value, and *noneAction* otherwise.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Option_Match__2">Match(T, TResult)(Option(T), Func(Option(T), TResult), Func(TResult))</a></td><td>
Calls *someFunc* if *option* has value, and *noneFunc* otherwise.</td></tr></table>&nbsp;
<a href="#option-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_CodeJam_Option">Option Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />