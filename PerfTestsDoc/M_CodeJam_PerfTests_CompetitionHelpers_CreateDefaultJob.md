# CompetitionHelpers.CreateDefaultJob Method 
 

Helper for custom configs: creates default job for the config.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests">CodeJam.PerfTests</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IJob CreateDefaultJob(
	Platform platform = Platform.Host
)
```

**VB**<br />
``` VB
Public Shared Function CreateDefaultJob ( 
	Optional platform As Platform = Platform.Host
) As IJob
```

**F#**<br />
``` F#
static member CreateDefaultJob : 
        ?platform : Platform 
(* Defaults:
        let _platform = defaultArg platform Platform.Host
*)
-> IJob 

```

<br />

#### Parameters
&nbsp;<dl><dt>platform (Optional)</dt><dd>Type: Platform<br />Target platform for the job.</dd></dl>

#### Return Value
Type: IJob<br />Default job for the config.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_CompetitionHelpers">CompetitionHelpers Class</a><br /><a href="N_CodeJam_PerfTests">CodeJam.PerfTests Namespace</a><br />