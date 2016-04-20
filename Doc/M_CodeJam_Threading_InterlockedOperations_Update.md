# InterlockedOperations.Update Method (Double, Double, Func(Double, Double, Double))
 _**\[This is preliminary documentation and is subject to change.\]**_

Implements lock-free update pattern implementation based on compare-and-swap loop

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static double Update(
	ref double value,
	double newValue,
	Func<double, double, double> updateCallback
)
```

**VB**<br />
``` VB
Public Shared Function Update ( 
	ByRef value As Double,
	newValue As Double,
	updateCallback As Func(Of Double, Double, Double)
) As Double
```

**F#**<br />
``` F#
static member Update : 
        value : float byref * 
        newValue : float * 
        updateCallback : Func<float, float, float> -> float 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="value"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Double@,System.Double,System.Func{System.Double,System.Double,System.Double})"\]</dd><dt>newValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="newValue"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Double@,System.Double,System.Func{System.Double,System.Double,System.Double})"\]</dd><dt>updateCallback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>, <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>, <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />\[Missing <param name="updateCallback"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Double@,System.Double,System.Func{System.Double,System.Double,System.Double})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />\[Missing <returns> documentation for "M:CodeJam.Threading.InterlockedOperations.Update(System.Double@,System.Double,System.Func{System.Double,System.Double,System.Double})"\]

## Remarks
Uses the same approach that used by c# compiler in event subscription methods

## See Also


#### Reference
<a href="T_CodeJam_Threading_InterlockedOperations">InterlockedOperations Class</a><br /><a href="Overload_CodeJam_Threading_InterlockedOperations_Update">Update Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />