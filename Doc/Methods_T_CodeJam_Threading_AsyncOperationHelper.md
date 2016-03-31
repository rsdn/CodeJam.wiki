# AsyncOperationHelper Methods
 _**\[This is preliminary documentation and is subject to change.\]**_

The <a href="T_CodeJam_Threading_AsyncOperationHelper">AsyncOperationHelper</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_CreateOperation">CreateOperation</a></td><td>
Returns an <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">AsyncOperation</a> for tracking the duration of a particular asynchronous operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_Post">Post</a></td><td>
Invokes a *runner* on the thread or context appropriate for the application model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_PostOperationCompleted">PostOperationCompleted</a></td><td>
Ends the lifetime of an asynchronous operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_RunAsync">RunAsync(Action(AsyncOperation))</a></td><td>
Gets thread from pool and run *runner* inside it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_RunAsync_1">RunAsync(Action(AsyncOperation), Action)</a></td><td>
Gets thread from pool and run *runner* inside it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_Send">Send(AsyncOperation, Action)</a></td><td>
Invokes a *runner* on the thread or context appropriate for the application model and waits for it completion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_Send__1">Send(T)(AsyncOperation, Func(T))</a></td><td>
Invokes a *runner* on the thread or context appropriate for the application model and returns result.</td></tr></table>&nbsp;
<a href="#asyncoperationhelper-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_CodeJam_Threading_AsyncOperationHelper">AsyncOperationHelper Class</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />