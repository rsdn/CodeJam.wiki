# Competition.Run Method (Type, ICompetitionConfig)
 

Runs the benchmark.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests">CodeJam.PerfTests</a><br />**Assemblies:**&nbsp;&nbsp;CodeJam.PerfTests.MSTest (in CodeJam.PerfTests.MSTest.dll) Version: 1.1.0.0 (1.1.0.0)<br />&nbsp;&nbsp;CodeJam.PerfTests.NUnit (in CodeJam.PerfTests.NUnit.dll) Version: 1.1.0.0 (1.1.0.0)<br />&nbsp;&nbsp;CodeJam.PerfTests.xUnit (in CodeJam.PerfTests.xUnit.dll) Version: 1.1.0.0 (1.1.0.0)<br />

## Syntax

**C#**<br />
``` C#
public static void Run(
	Type benchmarkType,
	ICompetitionConfig competitionConfig = null
)
```

**VB**<br />
``` VB
Public Shared Sub Run ( 
	benchmarkType As Type,
	Optional competitionConfig As ICompetitionConfig = Nothing
)
```

**F#**<br />
``` F#
static member Run : 
        benchmarkType : Type * 
        ?competitionConfig : ICompetitionConfig 
(* Defaults:
        let _competitionConfig = defaultArg competitionConfig null
*)
-> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>benchmarkType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Benchmark class to run.</dd><dt>competitionConfig (Optional)</dt><dd>Type: <a href="T_CodeJam_PerfTests_Configs_ICompetitionConfig">CodeJam.PerfTests.Configs.ICompetitionConfig</a><br />The competition config. If`null` config from <a href="T_CodeJam_PerfTests_CompetitionConfigAttribute">CompetitionConfigAttribute</a> will be used.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Competition">Competition Class</a><br /><a href="Overload_CodeJam_PerfTests_Competition_Run">Run Overload</a><br /><a href="N_CodeJam_PerfTests">CodeJam.PerfTests Namespace</a><br />