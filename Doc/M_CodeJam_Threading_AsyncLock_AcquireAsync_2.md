# AsyncLock.AcquireAsync Method (Int32, CancellationToken)
 

Acquires async lock.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Task<IDisposable> AcquireAsync(
	int timeout,
	CancellationToken cancellation
)
```

**VB**<br />
``` VB
Public Function AcquireAsync ( 
	timeout As Integer,
	cancellation As CancellationToken
) As Task(Of IDisposable)
```

**F#**<br />
``` F#
member AcquireAsync : 
        timeout : int * 
        cancellation : CancellationToken -> Task<IDisposable> 

```


#### Parameters
&nbsp;<dl><dt>timeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A number of milliseconds that represents the timeout to wait if lock already acquired, a -1 to wait indefinitely, or a 0 to return immediately.</dd><dt>cancellation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The CancellationToken token to observe.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>)<br />A task that returns <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> to release the lock.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The token has had cancellation requested.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/cke1faa2" target="_blank">TimeoutException</a></td><td>The timeout has expired.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Threading_AsyncLock">AsyncLock Class</a><br /><a href="Overload_CodeJam_Threading_AsyncLock_AcquireAsync">AcquireAsync Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />