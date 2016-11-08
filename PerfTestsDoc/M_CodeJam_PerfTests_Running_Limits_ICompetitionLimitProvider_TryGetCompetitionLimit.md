# ICompetitionLimitProvider.TryGetCompetitionLimit Method 
 

Limits for the benchmark.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
CompetitionLimit TryGetCompetitionLimit(
	Benchmark benchmark,
	Summary summary
)
```

**VB**<br />
``` VB
Function TryGetCompetitionLimit ( 
	benchmark As Benchmark,
	summary As Summary
) As CompetitionLimit
```

**F#**<br />
``` F#
abstract TryGetCompetitionLimit : 
        benchmark : Benchmark * 
        summary : Summary -> CompetitionLimit 

```

<br />

#### Parameters
&nbsp;<dl><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd><dt>summary</dt><dd>Type: Summary<br />Summary for the run.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimit">CompetitionLimit</a><br />Limits for the benchmark or `null` if none.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Limits_ICompetitionLimitProvider">ICompetitionLimitProvider Interface</a><br /><a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br />