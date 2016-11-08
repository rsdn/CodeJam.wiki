# MSTestCompetitionRunner.ReportAssertionsFailed Method 
 

Reports failed assertions to user.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests.MSTest (in CodeJam.PerfTests.MSTest.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override void ReportAssertionsFailed(
	string messages,
	CompetitionState competitionState
)
```

**VB**<br />
``` VB
Protected Overrides Sub ReportAssertionsFailed ( 
	messages As String,
	competitionState As CompetitionState
)
```

**F#**<br />
``` F#
abstract ReportAssertionsFailed : 
        messages : string * 
        competitionState : CompetitionState -> unit 
override ReportAssertionsFailed : 
        messages : string * 
        competitionState : CompetitionState -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>messages</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The messages to report.</dd><dt>competitionState</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Core_CompetitionState">CodeJam.PerfTests.Running.Core.CompetitionState</a><br />State of the run.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_MSTestCompetitionRunner">MSTestCompetitionRunner Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />