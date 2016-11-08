# MSTestCompetitionRunner.OverrideLoggers Method 
 

Override competition loggers.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests.MSTest (in CodeJam.PerfTests.MSTest.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override List<ILogger> OverrideLoggers(
	ICompetitionConfig competitionConfig
)
```

**VB**<br />
``` VB
Protected Overrides Function OverrideLoggers ( 
	competitionConfig As ICompetitionConfig
) As List(Of ILogger)
```

**F#**<br />
``` F#
abstract OverrideLoggers : 
        competitionConfig : ICompetitionConfig -> List<ILogger> 
override OverrideLoggers : 
        competitionConfig : ICompetitionConfig -> List<ILogger> 
```

<br />

#### Parameters
&nbsp;<dl><dt>competitionConfig</dt><dd>Type: <a href="T_CodeJam_PerfTests_Configs_ICompetitionConfig">CodeJam.PerfTests.Configs.ICompetitionConfig</a><br />The competition config.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(ILogger)<br />The loggers for the competition

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_MSTestCompetitionRunner">MSTestCompetitionRunner Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />