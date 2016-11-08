# TimingsExporter.ExportToLog Method 
 

Exports to log.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Exporters">CodeJam.PerfTests.Exporters</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public override void ExportToLog(
	Summary summary,
	ILogger logger
)
```

**VB**<br />
``` VB
Public Overrides Sub ExportToLog ( 
	summary As Summary,
	logger As ILogger
)
```

**F#**<br />
``` F#
abstract ExportToLog : 
        summary : Summary * 
        logger : ILogger -> unit 
override ExportToLog : 
        summary : Summary * 
        logger : ILogger -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>summary</dt><dd>Type: Summary<br />Summary for the run.</dd><dt>logger</dt><dd>Type: ILogger<br />The logger.</dd></dl>

#### Implements
IExporter.ExportToLog(Summary, ILogger)<br />

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Exporters_TimingsExporter">TimingsExporter Class</a><br /><a href="N_CodeJam_PerfTests_Exporters">CodeJam.PerfTests.Exporters Namespace</a><br />