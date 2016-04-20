# InterlockedOperations.Update Method (Single, Single, Func(Single, Single, Single))
 _**\[This is preliminary documentation and is subject to change.\]**_

Implements lock-free update pattern implementation based on compare-and-swap loop

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static float Update(
	ref float value,
	float newValue,
	Func<float, float, float> updateCallback
)
```

**VB**<br />
``` VB
Public Shared Function Update ( 
	ByRef value As Single,
	newValue As Single,
	updateCallback As Func(Of Single, Single, Single)
) As Single
```

**F#**<br />
``` F#
static member Update : 
        value : float32 byref * 
        newValue : float32 * 
        updateCallback : Func<float32, float32, float32> -> float32 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />\[Missing <param name="value"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Single@,System.Single,System.Func{System.Single,System.Single,System.Single})"\]</dd><dt>newValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />\[Missing <param name="newValue"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Single@,System.Single,System.Func{System.Single,System.Single,System.Single})"\]</dd><dt>updateCallback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>, <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>, <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>)<br />\[Missing <param name="updateCallback"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Single@,System.Single,System.Func{System.Single,System.Single,System.Single})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a><br />\[Missing <returns> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Single@,System.Single,System.Func{System.Single,System.Single,System.Single})"\]

## Remarks
Uses the same approach that used by c# compiler in event subscription methods

## See Also


#### Reference
<a href="T_CodeJam_Threading_InterlockedOperations">InterlockedOperations Class</a><br /><a href="Overload_CodeJam_Threading_InterlockedOperations_Update">Update Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />