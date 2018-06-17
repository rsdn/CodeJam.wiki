# TaskHelper.WaitAll Method (IEnumerable(Task), TimeSpan, CancellationToken)
 

Waits for all of the provided <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> objects to complete execution within a specified <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> or until the wait is cancelled.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static bool WaitAll(
	this IEnumerable<Task> tasks,
	TimeSpan timeout,
	CancellationToken cancellation
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WaitAll ( 
	tasks As IEnumerable(Of Task),
	timeout As TimeSpan,
	cancellation As CancellationToken
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WaitAll : 
        tasks : IEnumerable<Task> * 
        timeout : TimeSpan * 
        cancellation : CancellationToken -> bool 

```


#### Parameters
&nbsp;<dl><dt>tasks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a>)<br /><a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> instances on which to wait.</dd><dt>timeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> to wait, or <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> that represents -1 milliseconds to wait indefinitely.</dd><dt>cancellation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> to observe while waiting for the tasks to complete.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if all of the <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> instances completed execution within the allotted time; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Threading_TaskHelper">TaskHelper Class</a><br /><a href="Overload_CodeJam_Threading_TaskHelper_WaitAll">WaitAll Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />