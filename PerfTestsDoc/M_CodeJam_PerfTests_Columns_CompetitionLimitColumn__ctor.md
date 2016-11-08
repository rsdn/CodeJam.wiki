# CompetitionLimitColumn Constructor 
 

Initializes a new instance of the <a href="T_CodeJam_PerfTests_Columns_CompetitionLimitColumn">CompetitionLimitColumn</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Columns">CodeJam.PerfTests.Columns</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public CompetitionLimitColumn(
	ICompetitionLimitProvider competitionLimitProvider,
	bool useMaxRatio
)
```

**VB**<br />
``` VB
Public Sub New ( 
	competitionLimitProvider As ICompetitionLimitProvider,
	useMaxRatio As Boolean
)
```

**F#**<br />
``` F#
new : 
        competitionLimitProvider : ICompetitionLimitProvider * 
        useMaxRatio : bool -> CompetitionLimitColumn
```

<br />

#### Parameters
&nbsp;<dl><dt>competitionLimitProvider</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Limits_ICompetitionLimitProvider">CodeJam.PerfTests.Running.Limits.ICompetitionLimitProvider</a><br />The competition limit provider.</dd><dt>useMaxRatio</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Use maximum timing ratio relative to the baseline. if set to `false` the minimum one used.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Columns_CompetitionLimitColumn">CompetitionLimitColumn Class</a><br /><a href="N_CodeJam_PerfTests_Columns">CodeJam.PerfTests.Columns Namespace</a><br />