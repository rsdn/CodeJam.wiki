# TaskHelper Class
 

Helper methods for <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> and <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task(TResult)</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Threading.TaskHelper<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static class TaskHelper
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class TaskHelper
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type TaskHelper =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll">WaitAll(IEnumerable(Task))</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_6">WaitAll(Task[])</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_1">WaitAll(IEnumerable(Task), Int32)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified number of milliseconds or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_3">WaitAll(IEnumerable(Task), CancellationToken)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified number of milliseconds or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_4">WaitAll(IEnumerable(Task), TimeSpan)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_7">WaitAll(Task[], Int32)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified number of milliseconds or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_9">WaitAll(Task[], CancellationToken)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified number of milliseconds or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_10">WaitAll(Task[], TimeSpan)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_2">WaitAll(IEnumerable(Task), Int32, CancellationToken)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified number of milliseconds or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_5">WaitAll(IEnumerable(Task), TimeSpan, CancellationToken)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_8">WaitAll(Task[], Int32, CancellationToken)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified number of milliseconds or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WaitAll_11">WaitAll(Task[], TimeSpan, CancellationToken)</a></td><td>
Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> or until the wait is cancelled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WhenAll">WhenAll(IEnumerable(Task))</a></td><td>
Creates a task that will complete when all of the <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects in an enumerable collection have completed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WhenAll_1">WhenAll(Task[])</a></td><td>
Creates a task that will complete when all of the <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects in an enumerable collection have completed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WhenAll__1">WhenAll(TResult)(IEnumerable(Task(TResult)))</a></td><td>
Creates a task that will complete when all of the <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task(TResult)</a> objects in an enumerable collection have completed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WhenAll__1_1">WhenAll(TResult)(Task(TResult)[])</a></td><td>
Creates a task that will complete when all of the <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task(TResult)</a> objects in an enumerable collection have completed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WhenAny">WhenAny(IEnumerable(Task))</a></td><td>
Creates a task that will complete when any of the supplied tasks have completed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WhenAny_1">WhenAny(Task[])</a></td><td>
Creates a task that will complete when any of the supplied tasks have completed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WhenAny__1">WhenAny(TResult)(IEnumerable(Task(TResult)))</a></td><td>
Creates a task that will complete when any of the supplied tasks have completed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_TaskHelper_WhenAny__1_1">WhenAny(TResult)(Task(TResult)[])</a></td><td>
Creates a task that will complete when any of the supplied tasks have completed.</td></tr></table>&nbsp;
<a href="#taskhelper-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />