# AppConfigOptions.TroubleshootingMode Property 
 

Enables <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_DetailedLogging">DetailedLogging</a> and <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_AllowDebugBuilds">AllowDebugBuilds</a> options. Adds the <a href="T_CodeJam_PerfTests_Exporters_TimingsExporter">TimingsExporter</a> exporter. Also, the <a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_Loggers">Loggers</a> will be threated as if set to .

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public bool TroubleshootingMode { get; set; }
```

**VB**<br />
``` VB
Public Property TroubleshootingMode As Boolean
	Get
	Set
```

**F#**<br />
``` F#
member TroubleshootingMode : bool with get, set

```

<br />

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` to enable troubleshooting mode.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_AppConfigOptions">AppConfigOptions Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br /><a href="T_CodeJam_PerfTests_Running_Core_AppConfigLoggers">AppConfigLoggers.Both</a><br />