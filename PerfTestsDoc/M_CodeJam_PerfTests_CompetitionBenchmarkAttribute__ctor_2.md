# CompetitionBenchmarkAttribute Constructor (Double, Double)
 

Marks the competition benchmark.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests">CodeJam.PerfTests</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public CompetitionBenchmarkAttribute(
	double minRatio,
	double maxRatio
)
```

**VB**<br />
``` VB
Public Sub New ( 
	minRatio As Double,
	maxRatio As Double
)
```

**F#**<br />
``` F#
new : 
        minRatio : float * 
        maxRatio : float -> CompetitionBenchmarkAttribute
```

<br />

#### Parameters
&nbsp;<dl><dt>minRatio</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The minimum timing ratio relative to the baseline. Use <a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_Empty">Empty</a> (used by default) to mark the limit as unset but updateable during the annotation. Use <a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IgnoreValue">IgnoreValue</a> to ignore the limit.</dd><dt>maxRatio</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The maximum timing ratio relative to the baseline. Use <a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_Empty">Empty</a> (used by default) to mark the limit as unset but updateable during the annotation. Use <a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IgnoreValue">IgnoreValue</a> to ignore the limit.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_CompetitionBenchmarkAttribute">CompetitionBenchmarkAttribute Class</a><br /><a href="Overload_CodeJam_PerfTests_CompetitionBenchmarkAttribute__ctor">CompetitionBenchmarkAttribute Overload</a><br /><a href="N_CodeJam_PerfTests">CodeJam.PerfTests Namespace</a><br />