# CompetitionLimitProviderBase.TryGetReports Method 
 

Reports for the benchmark and the baseline.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected static bool TryGetReports(
	Benchmark benchmark,
	Summary summary,
	out BenchmarkReport baselineReport,
	out BenchmarkReport benchmarkReport
)
```

**VB**<br />
``` VB
Protected Shared Function TryGetReports ( 
	benchmark As Benchmark,
	summary As Summary,
	<OutAttribute> ByRef baselineReport As BenchmarkReport,
	<OutAttribute> ByRef benchmarkReport As BenchmarkReport
) As Boolean
```

**F#**<br />
``` F#
static member TryGetReports : 
        benchmark : Benchmark * 
        summary : Summary * 
        baselineReport : BenchmarkReport byref * 
        benchmarkReport : BenchmarkReport byref -> bool 

```

<br />

#### Parameters
&nbsp;<dl><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd><dt>summary</dt><dd>Type: Summary<br />Summary for the run.</dd><dt>baselineReport</dt><dd>Type: BenchmarkReport<br />The baseline report.</dd><dt>benchmarkReport</dt><dd>Type: BenchmarkReport<br />The benchmark report.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if all is ok.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase">CompetitionLimitProviderBase Class</a><br /><a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br />