# InterlockedOperations.Initialize Method (Double, Double, Double)
 _**\[This is preliminary documentation and is subject to change.\]**_

Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *initializedValue* only if the current value is *uninitializedValue*.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static double Initialize(
	ref double target,
	double initializedValue,
	double uninitializedValue
)
```

**VB**<br />
``` VB
Public Shared Function Initialize ( 
	ByRef target As Double,
	initializedValue As Double,
	uninitializedValue As Double
) As Double
```

**F#**<br />
``` F#
static member Initialize : 
        target : float byref * 
        initializedValue : float * 
        uninitializedValue : float -> float 

```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Reference to the target location.</dd><dt>initializedValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The value to use if the target is currently uninitialized.</dd><dt>uninitializedValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The uninitialized value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The new value referenced by *target*. Note that this is nearly always more useful than the usual return from <a href="http://msdn2.microsoft.com/en-us/library/cd0811yf" target="_blank">CompareExchange(Double, Double, Double)</a> because it saves another read to *target*.

## See Also


#### Reference
<a href="T_CodeJam_Threading_InterlockedOperations">InterlockedOperations Class</a><br /><a href="Overload_CodeJam_Threading_InterlockedOperations_Initialize">Initialize Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />