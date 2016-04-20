# InterlockedOperations.Update Method (Int32, Int32, Func(Int32, Int32, Int32))
 _**\[This is preliminary documentation and is subject to change.\]**_

Implements lock-free update pattern implementation based on compare-and-swap loop

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static int Update(
	ref int value,
	int newValue,
	Func<int, int, int> updateCallback
)
```

**VB**<br />
``` VB
Public Shared Function Update ( 
	ByRef value As Integer,
	newValue As Integer,
	updateCallback As Func(Of Integer, Integer, Integer)
) As Integer
```

**F#**<br />
``` F#
static member Update : 
        value : int byref * 
        newValue : int * 
        updateCallback : Func<int, int, int> -> int 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="value"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Int32@,System.Int32,System.Func{System.Int32,System.Int32,System.Int32})"\]</dd><dt>newValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="newValue"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Int32@,System.Int32,System.Func{System.Int32,System.Int32,System.Int32})"\]</dd><dt>updateCallback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />\[Missing <param name="updateCallback"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Int32@,System.Int32,System.Func{System.Int32,System.Int32,System.Int32})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Int32@,System.Int32,System.Func{System.Int32,System.Int32,System.Int32})"\]

## Remarks
Uses the same approach that used by c# compiler in event subscription methods

## See Also


#### Reference
<a href="T_CodeJam_Threading_InterlockedOperations">InterlockedOperations Class</a><br /><a href="Overload_CodeJam_Threading_InterlockedOperations_Update">Update Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />