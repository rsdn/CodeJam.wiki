# PercentileLimitProvider Constructor 
 

Initializes a new instance of the <a href="T_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider">PercentileLimitProvider</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public PercentileLimitProvider(
	int minRatioPercentile,
	int maxRatioPercentile,
	int limitModeDelta
)
```

**VB**<br />
``` VB
Public Sub New ( 
	minRatioPercentile As Integer,
	maxRatioPercentile As Integer,
	limitModeDelta As Integer
)
```

**F#**<br />
``` F#
new : 
        minRatioPercentile : int * 
        maxRatioPercentile : int * 
        limitModeDelta : int -> PercentileLimitProvider
```

<br />

#### Parameters
&nbsp;<dl><dt>minRatioPercentile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The percentile for the minimum timing ratio.</dd><dt>maxRatioPercentile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />>The percentile for the maximum timing ratio.</dd><dt>limitModeDelta</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Delta to loose percentiles by. Used for <a href="M_CodeJam_PerfTests_Running_Limits_ICompetitionLimitProvider_TryGetCompetitionLimit">TryGetCompetitionLimit(Benchmark, Summary)</a>.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider">PercentileLimitProvider Class</a><br /><a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br />