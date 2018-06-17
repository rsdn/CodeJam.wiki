# AsyncLock.AcquireSync Method (TimeSpan, CancellationToken)
 

Synchronously acquires async lock.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public IDisposable AcquireSync(
	TimeSpan timeout,
	CancellationToken cancellation
)
```

**VB**<br />
``` VB
Public Function AcquireSync ( 
	timeout As TimeSpan,
	cancellation As CancellationToken
) As IDisposable
```

**F#**<br />
``` F#
member AcquireSync : 
        timeout : TimeSpan * 
        cancellation : CancellationToken -> IDisposable 

```


#### Parameters
&nbsp;<dl><dt>timeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> that represents the timeout to wait if lock already acquired, a <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> that represents -1 milliseconds to wait indefinitely, or a <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> that represents 0 milliseconds to return immediately.</dd><dt>cancellation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The CancellationToken token to observe.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> to release the lock.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The token has had cancellation requested.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/cke1faa2" target="_blank">TimeoutException</a></td><td>The timeout has expired.</td></tr></table>

## Remarks
Should be used only in specific scenario, when sync and async code uses lock together

## See Also


#### Reference
<a href="T_CodeJam_Threading_AsyncLock">AsyncLock Class</a><br /><a href="Overload_CodeJam_Threading_AsyncLock_AcquireSync">AcquireSync Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />