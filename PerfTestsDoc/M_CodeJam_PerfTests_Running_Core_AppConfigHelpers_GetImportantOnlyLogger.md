# AppConfigHelpers.GetImportantOnlyLogger Method 
 

Helper for custom configs: creates important info logger for current assembly.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ILogger GetImportantOnlyLogger(
	Assembly targetAssembly
)
```

**VB**<br />
``` VB
Public Shared Function GetImportantOnlyLogger ( 
	targetAssembly As Assembly
) As ILogger
```

**F#**<br />
``` F#
static member GetImportantOnlyLogger : 
        targetAssembly : Assembly -> ILogger 

```

<br />

#### Parameters
&nbsp;<dl><dt>targetAssembly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />Assembly with performance tests.</dd></dl>

#### Return Value
Type: ILogger<br />Important info logger for assembly.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_AppConfigHelpers">AppConfigHelpers Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />