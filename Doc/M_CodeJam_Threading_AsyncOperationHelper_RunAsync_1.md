# AsyncOperationHelper.RunAsync Method (Action(AsyncOperation), Action)
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets thread from pool and run *runner* inside it.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void RunAsync(
	Action<AsyncOperation> runner,
	Action completeHandler
)
```

**VB**<br />
``` VB
Public Shared Sub RunAsync ( 
	runner As Action(Of AsyncOperation),
	completeHandler As Action
)
```

**F#**<br />
``` F#
static member RunAsync : 
        runner : Action<AsyncOperation> * 
        completeHandler : Action -> unit 

```


#### Parameters
&nbsp;<dl><dt>runner</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">AsyncOperation</a>)<br />Action to run inside created thread</dd><dt>completeHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />Action called after *runner* complete execution. Synchronized with method calling thread.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Threading_AsyncOperationHelper">AsyncOperationHelper Class</a><br /><a href="Overload_CodeJam_Threading_AsyncOperationHelper_RunAsync">RunAsync Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />