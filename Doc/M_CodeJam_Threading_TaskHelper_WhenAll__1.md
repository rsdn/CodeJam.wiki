# TaskHelper.WhenAll(*TResult*) Method (IEnumerable(Task(*TResult*)))
 

Creates a task that will complete when all of the <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task(TResult)</a> objects in an enumerable collection have completed.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static Task<TResult[]> WhenAll<TResult>(
	this IEnumerable<Task<TResult>> tasks
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WhenAll(Of TResult) ( 
	tasks As IEnumerable(Of Task(Of TResult))
) As Task(Of TResult())
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WhenAll : 
        tasks : IEnumerable<Task<'TResult>> -> Task<'TResult[]> 

```


#### Parameters
&nbsp;<dl><dt>tasks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(*TResult*))<br />The tasks to wait on for completion.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>The type of the completed task.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(*TResult*[])<br />A task that represents the completion of all of the supplied tasks.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(*TResult*)). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Threading_TaskHelper">TaskHelper Class</a><br /><a href="Overload_CodeJam_Threading_TaskHelper_WhenAll">WhenAll Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />