# ManualCompetitionConfig.PreviousRunLogUri Property 
 

URI of the log that contains competition limits from previous run(s). Relative paths, absolute paths and web URLs are supported. If <a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a> set to `true`, the annotations will be updated with limits from the log. Set <a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a>`true` to log the limits.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public string PreviousRunLogUri { get; set; }
```

**VB**<br />
``` VB
Public Property PreviousRunLogUri As String
	Get
	Set
```

**F#**<br />
``` F#
abstract PreviousRunLogUri : string with get, set
override PreviousRunLogUri : string with get, set
```

<br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The URI of the log that contains competition limits from previous run(s).

#### Implements
<a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_PreviousRunLogUri">ICompetitionConfig.PreviousRunLogUri</a><br />

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Configs_ManualCompetitionConfig">ManualCompetitionConfig Class</a><br /><a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs Namespace</a><br />