# AsyncLock.AcquireAsync Method 
 

Acquires async lock.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Task<IDisposable> AcquireAsync()
```

**VB**<br />
``` VB
Public Function AcquireAsync As Task(Of IDisposable)
```

**F#**<br />
``` F#
member AcquireAsync : unit -> Task<IDisposable> 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>)<br />A task that returns <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> to release the lock.

## See Also


#### Reference
<a href="T_CodeJam_Threading_AsyncLock">AsyncLock Class</a><br /><a href="Overload_CodeJam_Threading_AsyncLock_AcquireAsync">AcquireAsync Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />