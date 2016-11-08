# ConsoleCompetition.Run Method (Assembly, ICompetitionConfig)
 

Runs all benchmarks defined in the assembly.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Console">CodeJam.PerfTests.Running.Console</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IReadOnlyDictionary<Type, CompetitionState> Run(
	Assembly assembly,
	ICompetitionConfig competitionConfig = null
)
```

**VB**<br />
``` VB
Public Shared Function Run ( 
	assembly As Assembly,
	Optional competitionConfig As ICompetitionConfig = Nothing
) As IReadOnlyDictionary(Of Type, CompetitionState)
```

**F#**<br />
``` F#
static member Run : 
        assembly : Assembly * 
        ?competitionConfig : ICompetitionConfig 
(* Defaults:
        let _competitionConfig = defaultArg competitionConfig null
*)
-> IReadOnlyDictionary<Type, CompetitionState> 

```

<br />

#### Parameters
&nbsp;<dl><dt>assembly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />Assembly with benchmarks to run.</dd><dt>competitionConfig (Optional)</dt><dd>Type: <a href="T_CodeJam_PerfTests_Configs_ICompetitionConfig">CodeJam.PerfTests.Configs.ICompetitionConfig</a><br />The competition config. If`null` config from <a href="T_CodeJam_PerfTests_CompetitionConfigAttribute">CompetitionConfigAttribute</a> will be used.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/hh136548" target="_blank">IReadOnlyDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, <a href="T_CodeJam_PerfTests_Running_Core_CompetitionState">CompetitionState</a>)<br />The state of the competition for each benchmark that was run.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Console_ConsoleCompetition">ConsoleCompetition Class</a><br /><a href="Overload_CodeJam_PerfTests_Running_Console_ConsoleCompetition_Run">Run Overload</a><br /><a href="N_CodeJam_PerfTests_Running_Console">CodeJam.PerfTests.Running.Console Namespace</a><br />