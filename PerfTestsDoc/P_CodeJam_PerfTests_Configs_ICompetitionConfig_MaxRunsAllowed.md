# ICompetitionConfig.MaxRunsAllowed Property 
 

Total count of reruns allowed. Set this to zero to use default limit of 10 runs. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
int MaxRunsAllowed { get; }
```

**VB**<br />
``` VB
ReadOnly Property MaxRunsAllowed As Integer
	Get
```

**F#**<br />
``` F#
abstract MaxRunsAllowed : int with get

```

<br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The upper limits of rerun count.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Configs_ICompetitionConfig">ICompetitionConfig Interface</a><br /><a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs Namespace</a><br />