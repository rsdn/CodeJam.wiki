# CompetitionLimitProviderBase.TryGetCompetitionLimit Method (Benchmark, Summary)
 

Limits for the benchmark.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public CompetitionLimit TryGetCompetitionLimit(
	Benchmark benchmark,
	Summary summary
)
```

**VB**<br />
``` VB
Public Function TryGetCompetitionLimit ( 
	benchmark As Benchmark,
	summary As Summary
) As CompetitionLimit
```

**F#**<br />
``` F#
abstract TryGetCompetitionLimit : 
        benchmark : Benchmark * 
        summary : Summary -> CompetitionLimit 
override TryGetCompetitionLimit : 
        benchmark : Benchmark * 
        summary : Summary -> CompetitionLimit 
```

<br />

#### Parameters
&nbsp;<dl><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd><dt>summary</dt><dd>Type: Summary<br />Summary for the run.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimit">CompetitionLimit</a><br />Limits for the benchmark or `null` if none.

#### Implements
<a href="M_CodeJam_PerfTests_Running_Limits_ICompetitionLimitProvider_TryGetCompetitionLimit">ICompetitionLimitProvider.TryGetCompetitionLimit(Benchmark, Summary)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase">CompetitionLimitProviderBase Class</a><br /><a href="Overload_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase_TryGetCompetitionLimit">TryGetCompetitionLimit Overload</a><br /><a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br />