# CompetitionHelpers.CreateDefaultConfigReannotate Method 
 

Helper for custom configs: creates configuration that should be used in case the existing limits should be ignored.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests">CodeJam.PerfTests</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ManualCompetitionConfig CreateDefaultConfigReannotate(
	IJob job = null
)
```

**VB**<br />
``` VB
Public Shared Function CreateDefaultConfigReannotate ( 
	Optional job As IJob = Nothing
) As ManualCompetitionConfig
```

**F#**<br />
``` F#
static member CreateDefaultConfigReannotate : 
        ?job : IJob 
(* Defaults:
        let _job = defaultArg job null
*)
-> ManualCompetitionConfig 

```

<br />

#### Parameters
&nbsp;<dl><dt>job (Optional)</dt><dd>Type: IJob<br />The job for the config. Default one will be used if `null`.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_PerfTests_Configs_ManualCompetitionConfig">ManualCompetitionConfig</a><br />Configuration that should be used in case the existing limits should be ignored.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_CompetitionHelpers">CompetitionHelpers Class</a><br /><a href="N_CodeJam_PerfTests">CodeJam.PerfTests Namespace</a><br />