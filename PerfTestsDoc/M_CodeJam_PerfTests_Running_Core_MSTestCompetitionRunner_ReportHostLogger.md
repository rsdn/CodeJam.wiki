# MSTestCompetitionRunner.ReportHostLogger Method (CompetitionRunnerBase.HostLogger, Summary)
 

Reports content of the host logger to user.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests.MSTest (in CodeJam.PerfTests.MSTest.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected virtual void ReportHostLogger(
	CompetitionRunnerBase.HostLogger logger,
	Summary summary
)
```

**VB**<br />
``` VB
Protected Overridable Sub ReportHostLogger ( 
	logger As CompetitionRunnerBase.HostLogger,
	summary As Summary
)
```

**F#**<br />
``` F#
abstract ReportHostLogger : 
        logger : CompetitionRunnerBase.HostLogger * 
        summary : Summary -> unit 
override ReportHostLogger : 
        logger : CompetitionRunnerBase.HostLogger * 
        summary : Summary -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_HostLogger">CodeJam.PerfTests.Running.Core.CompetitionRunnerBase.HostLogger</a><br />The host logger.</dd><dt>summary</dt><dd>Type: Summary<br />The summary to report.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_MSTestCompetitionRunner">MSTestCompetitionRunner Class</a><br /><a href="Overload_CodeJam_PerfTests_Running_Core_MSTestCompetitionRunner_ReportHostLogger">ReportHostLogger Overload</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />