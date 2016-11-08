# CompetitionRunnerBase.OverrideAnalysers Method 
 

Override competition analysers.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected virtual List<IAnalyser> OverrideAnalysers(
	ICompetitionConfig competitionConfig
)
```

**VB**<br />
``` VB
Protected Overridable Function OverrideAnalysers ( 
	competitionConfig As ICompetitionConfig
) As List(Of IAnalyser)
```

**F#**<br />
``` F#
abstract OverrideAnalysers : 
        competitionConfig : ICompetitionConfig -> List<IAnalyser> 
override OverrideAnalysers : 
        competitionConfig : ICompetitionConfig -> List<IAnalyser> 
```

<br />

#### Parameters
&nbsp;<dl><dt>competitionConfig</dt><dd>Type: <a href="T_CodeJam_PerfTests_Configs_ICompetitionConfig">CodeJam.PerfTests.Configs.ICompetitionConfig</a><br />The competition config.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(IAnalyser)<br />The analysers for the competition

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />