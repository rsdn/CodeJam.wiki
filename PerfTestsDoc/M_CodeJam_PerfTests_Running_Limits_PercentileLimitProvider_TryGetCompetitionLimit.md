# PercentileLimitProvider.TryGetCompetitionLimit Method (BenchmarkReport, BenchmarkReport, Boolean)
 

Limits for the benchmark.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override CompetitionLimit TryGetCompetitionLimit(
	BenchmarkReport baselineReport,
	BenchmarkReport benchmarkReport,
	bool limitMode
)
```

**VB**<br />
``` VB
Protected Overrides Function TryGetCompetitionLimit ( 
	baselineReport As BenchmarkReport,
	benchmarkReport As BenchmarkReport,
	limitMode As Boolean
) As CompetitionLimit
```

**F#**<br />
``` F#
abstract TryGetCompetitionLimit : 
        baselineReport : BenchmarkReport * 
        benchmarkReport : BenchmarkReport * 
        limitMode : bool -> CompetitionLimit 
override TryGetCompetitionLimit : 
        baselineReport : BenchmarkReport * 
        benchmarkReport : BenchmarkReport * 
        limitMode : bool -> CompetitionLimit 
```

<br />

#### Parameters
&nbsp;<dl><dt>baselineReport</dt><dd>Type: BenchmarkReport<br />The baseline report.</dd><dt>benchmarkReport</dt><dd>Type: BenchmarkReport<br />The benchmark report.</dd><dt>limitMode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If `true` limit values should be returned. Actual values returned otherwise.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimit">CompetitionLimit</a><br />Limits for the benchmark or `null` if none.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider">PercentileLimitProvider Class</a><br /><a href="Overload_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider_TryGetCompetitionLimit">TryGetCompetitionLimit Overload</a><br /><a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br />