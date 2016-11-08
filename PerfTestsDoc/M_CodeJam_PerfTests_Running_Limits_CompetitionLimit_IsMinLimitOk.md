# CompetitionLimit.IsMinLimitOk Method 
 

Helper method for checking the value against min limit.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected static bool IsMinLimitOk(
	double minLimit,
	double value
)
```

**VB**<br />
``` VB
Protected Shared Function IsMinLimitOk ( 
	minLimit As Double,
	value As Double
) As Boolean
```

**F#**<br />
``` F#
static member IsMinLimitOk : 
        minLimit : float * 
        value : float -> bool 

```

<br />

#### Parameters
&nbsp;<dl><dt>minLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The limit.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The value to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the value fits into limit.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimit">CompetitionLimit Class</a><br /><a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br />