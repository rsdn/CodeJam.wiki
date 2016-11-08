# MSTestCompetitionRunner.CreateHostLogger Method 
 

Creates a host logger.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests.MSTest (in CodeJam.PerfTests.MSTest.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override CompetitionRunnerBase.HostLogger CreateHostLogger(
	HostLogMode hostLogMode
)
```

**VB**<br />
``` VB
Protected Overrides Function CreateHostLogger ( 
	hostLogMode As HostLogMode
) As CompetitionRunnerBase.HostLogger
```

**F#**<br />
``` F#
abstract CreateHostLogger : 
        hostLogMode : HostLogMode -> CompetitionRunnerBase.HostLogger 
override CreateHostLogger : 
        hostLogMode : HostLogMode -> CompetitionRunnerBase.HostLogger 
```

<br />

#### Parameters
&nbsp;<dl><dt>hostLogMode</dt><dd>Type: <a href="T_CodeJam_PerfTests_Loggers_HostLogMode">CodeJam.PerfTests.Loggers.HostLogMode</a><br />The host log mode.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_HostLogger">CompetitionRunnerBase.HostLogger</a><br />An instance of <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_HostLogger">CompetitionRunnerBase.HostLogger</a>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_MSTestCompetitionRunner">MSTestCompetitionRunner Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />