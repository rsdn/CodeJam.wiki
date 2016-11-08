# ICompetitionConfig.AllowLongRunningBenchmarks Property 
 

The analyser should not warn on benchmark runs that take longer than 0.5 sec to complete. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
bool AllowLongRunningBenchmarks { get; }
```

**VB**<br />
``` VB
ReadOnly Property AllowLongRunningBenchmarks As Boolean
	Get
```

**F#**<br />
``` F#
abstract AllowLongRunningBenchmarks : bool with get

```

<br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the analyser should not warn on benchmark runs that take longer than 0.5 sec to complete.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Configs_ICompetitionConfig">ICompetitionConfig Interface</a><br /><a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs Namespace</a><br />