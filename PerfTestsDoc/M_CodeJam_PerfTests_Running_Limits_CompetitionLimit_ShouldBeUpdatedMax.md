# CompetitionLimit.ShouldBeUpdatedMax Method 
 

Helper method for checking before extending the max limit. IMPORTANT: DO NOT replace with call to <a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IsMaxLimitOk">IsMaxLimitOk(Double, Double)</a>. Implementation may change in the future.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected static bool ShouldBeUpdatedMax(
	double maxLimit,
	double newMaxLimit
)
```

**VB**<br />
``` VB
Protected Shared Function ShouldBeUpdatedMax ( 
	maxLimit As Double,
	newMaxLimit As Double
) As Boolean
```

**F#**<br />
``` F#
static member ShouldBeUpdatedMax : 
        maxLimit : float * 
        newMaxLimit : float -> bool 

```

<br />

#### Parameters
&nbsp;<dl><dt>maxLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The maximum limit.</dd><dt>newMaxLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The new maximum limit.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the current limit should be replaced with new one.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimit">CompetitionLimit Class</a><br /><a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br />