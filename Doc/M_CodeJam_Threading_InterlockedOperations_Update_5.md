# InterlockedOperations.Update Method (Int64, Int64, Func(Int64, Int64, Int64))
 _**\[This is preliminary documentation and is subject to change.\]**_

Implements lock-free update pattern implementation based on compare-and-swap loop

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static long Update(
	ref long value,
	long newValue,
	Func<long, long, long> updateCallback
)
```

**VB**<br />
``` VB
Public Shared Function Update ( 
	ByRef value As Long,
	newValue As Long,
	updateCallback As Func(Of Long, Long, Long)
) As Long
```

**F#**<br />
``` F#
static member Update : 
        value : int64 byref * 
        newValue : int64 * 
        updateCallback : Func<int64, int64, int64> -> int64 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />\[Missing <param name="value"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Int64@,System.Int64,System.Func{System.Int64,System.Int64,System.Int64})"\]</dd><dt>newValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />\[Missing <param name="newValue"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Int64@,System.Int64,System.Func{System.Int64,System.Int64,System.Int64})"\]</dd><dt>updateCallback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>, <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>, <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>)<br />\[Missing <param name="updateCallback"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Int64@,System.Int64,System.Func{System.Int64,System.Int64,System.Int64})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />\[Missing <returns> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Int64@,System.Int64,System.Func{System.Int64,System.Int64,System.Int64})"\]

## Remarks
Uses the same approach that used by c# compiler in event subscription methods

## See Also


#### Reference
<a href="T_CodeJam_Threading_InterlockedOperations">InterlockedOperations Class</a><br /><a href="Overload_CodeJam_Threading_InterlockedOperations_Update">Update Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />