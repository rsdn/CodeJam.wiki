# CompetitionLimit.ShouldBeUpdatedMin Method 
 

Helper method for checking before extending the min limit. IMPORTANT: DO NOT replace with call to <a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IsMinLimitOk">IsMinLimitOk(Double, Double)</a>. Implementation may change in the future.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected static bool ShouldBeUpdatedMin(
	double minLimit,
	double newMinLimit
)
```

**VB**<br />
``` VB
Protected Shared Function ShouldBeUpdatedMin ( 
	minLimit As Double,
	newMinLimit As Double
) As Boolean
```

**F#**<br />
``` F#
static member ShouldBeUpdatedMin : 
        minLimit : float * 
        newMinLimit : float -> bool 

```

<br />

#### Parameters
&nbsp;<dl><dt>minLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The minimum limit.</dd><dt>newMinLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The new minimum limit.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the current limit should be replaced with new one.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimit">CompetitionLimit Class</a><br /><a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br />