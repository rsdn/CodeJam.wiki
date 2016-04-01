# AsyncOperationHelper Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Extension and utility methods for <a href="http://msdn2.microsoft.com/en-us/library/w30yxzdy" target="_blank">AsyncOperationManager</a> and <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">AsyncOperation</a>


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Threading.AsyncOperationHelper<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class AsyncOperationHelper
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PublicAPIAttribute>
Public NotInheritable Class AsyncOperationHelper
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
[<PublicAPIAttribute>]
type AsyncOperationHelper =  class end
```

The AsyncOperationHelper type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_CreateOperation">CreateOperation</a></td><td>
Returns an <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">AsyncOperation</a> for tracking the duration of a particular asynchronous operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_Post">Post</a></td><td>
Invokes a *runner* on the thread or context appropriate for the application model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_PostOperationCompleted">PostOperationCompleted</a></td><td>
Ends the lifetime of an asynchronous operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_RunAsync">RunAsync(Action(AsyncOperation))</a></td><td>
Gets thread from pool and run *runner* inside it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_RunAsync_1">RunAsync(Action(AsyncOperation), Action)</a></td><td>
Gets thread from pool and run *runner* inside it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_Send">Send(AsyncOperation, Action)</a></td><td>
Invokes a *runner* on the thread or context appropriate for the application model and waits for it completion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_AsyncOperationHelper_Send__1">Send(T)(AsyncOperation, Func(T))</a></td><td>
Invokes a *runner* on the thread or context appropriate for the application model and returns result.</td></tr></table>&nbsp;
<a href="#asyncoperationhelper-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />