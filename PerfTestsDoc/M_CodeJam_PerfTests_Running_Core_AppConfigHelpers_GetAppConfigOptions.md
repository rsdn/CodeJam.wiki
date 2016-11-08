# AppConfigHelpers.GetAppConfigOptions Method 
 

Reads assembly level options config section.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static AppConfigOptions GetAppConfigOptions(
	params Assembly[] assembliesToCheck
)
```

**VB**<br />
``` VB
Public Shared Function GetAppConfigOptions ( 
	ParamArray assembliesToCheck As Assembly()
) As AppConfigOptions
```

**F#**<br />
``` F#
static member GetAppConfigOptions : 
        assembliesToCheck : Assembly[] -> AppConfigOptions 

```

<br />

#### Parameters
&nbsp;<dl><dt>assembliesToCheck</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a>[]<br />Assemblies to check for the config section if the app.config does not contain the section.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_PerfTests_Running_Core_AppConfigOptions">AppConfigOptions</a><br />Configuration section from the app.config, *assembliesToCheck* or CodeJam.PerfTests assembly (first wins).

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_AppConfigHelpers">AppConfigHelpers Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />