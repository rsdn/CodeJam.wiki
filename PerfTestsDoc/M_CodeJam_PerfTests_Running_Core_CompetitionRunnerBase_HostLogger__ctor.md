# CompetitionRunnerBase.HostLogger Constructor 
 

Initializes a new instance of the <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_HostLogger">CompetitionRunnerBase.HostLogger</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected HostLogger(
	ILogger wrappedLogger,
	HostLogMode logMode
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	wrappedLogger As ILogger,
	logMode As HostLogMode
)
```

**F#**<br />
``` F#
new : 
        wrappedLogger : ILogger * 
        logMode : HostLogMode -> HostLogger
```

<br />

#### Parameters
&nbsp;<dl><dt>wrappedLogger</dt><dd>Type: ILogger<br />The logger to redirect the output. Cannot be null.</dd><dt>logMode</dt><dd>Type: <a href="T_CodeJam_PerfTests_Loggers_HostLogMode">CodeJam.PerfTests.Loggers.HostLogMode</a><br />Host logging mode.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_HostLogger">CompetitionRunnerBase.HostLogger Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />