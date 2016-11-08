# AppConfigHelpers.CreateAppCompetitionConfig Method 
 

Reusable factory method for the config.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ManualCompetitionConfig CreateAppCompetitionConfig(
	Assembly targetAssembly,
	AppConfigOptions createOptions,
	IJob job = null
)
```

**VB**<br />
``` VB
Public Shared Function CreateAppCompetitionConfig ( 
	targetAssembly As Assembly,
	createOptions As AppConfigOptions,
	Optional job As IJob = Nothing
) As ManualCompetitionConfig
```

**F#**<br />
``` F#
static member CreateAppCompetitionConfig : 
        targetAssembly : Assembly * 
        createOptions : AppConfigOptions * 
        ?job : IJob 
(* Defaults:
        let _job = defaultArg job null
*)
-> ManualCompetitionConfig 

```

<br />

#### Parameters
&nbsp;<dl><dt>targetAssembly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />The assembly for which the config should be created.</dd><dt>createOptions</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Core_AppConfigOptions">CodeJam.PerfTests.Running.Core.AppConfigOptions</a><br />Assembly-level options.</dd><dt>job (Optional)</dt><dd>Type: IJob<br />The job for the config. Default one will be used if `null`.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_PerfTests_Configs_ManualCompetitionConfig">ManualCompetitionConfig</a><br />Config for the competition.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_AppConfigHelpers">AppConfigHelpers Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />