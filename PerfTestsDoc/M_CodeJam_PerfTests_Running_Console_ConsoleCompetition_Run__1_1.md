# ConsoleCompetition.Run(*T*) Method (*T*, ICompetitionConfig)
 

Runs the benchmark.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Console">CodeJam.PerfTests.Running.Console</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompetitionState Run<T>(
	T thisReference,
	ICompetitionConfig competitionConfig = null
)
where T : class

```

**VB**<br />
``` VB
Public Shared Function Run(Of T As Class) ( 
	thisReference As T,
	Optional competitionConfig As ICompetitionConfig = Nothing
) As CompetitionState
```

**F#**<br />
``` F#
static member Run : 
        thisReference : 'T * 
        ?competitionConfig : ICompetitionConfig 
(* Defaults:
        let _competitionConfig = defaultArg competitionConfig null
*)
-> CompetitionState  when 'T : not struct

```

<br />

#### Parameters
&nbsp;<dl><dt>thisReference</dt><dd>Type: *T*<br />Reference used to infer type of the benchmark.</dd><dt>competitionConfig (Optional)</dt><dd>Type: <a href="T_CodeJam_PerfTests_Configs_ICompetitionConfig">CodeJam.PerfTests.Configs.ICompetitionConfig</a><br />The competition config. If`null` config from <a href="T_CodeJam_PerfTests_CompetitionConfigAttribute">CompetitionConfigAttribute</a> will be used.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Benchmark class to run.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_PerfTests_Running_Core_CompetitionState">CompetitionState</a><br />The state of the competition.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Console_ConsoleCompetition">ConsoleCompetition Class</a><br /><a href="Overload_CodeJam_PerfTests_Running_Console_ConsoleCompetition_Run">Run Overload</a><br /><a href="N_CodeJam_PerfTests_Running_Console">CodeJam.PerfTests.Running.Console Namespace</a><br />