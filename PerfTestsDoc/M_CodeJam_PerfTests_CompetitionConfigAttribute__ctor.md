# CompetitionConfigAttribute Constructor (Func(ICompetitionConfig))
 

Initializes a new instance of the <a href="T_CodeJam_PerfTests_CompetitionConfigAttribute">CompetitionConfigAttribute</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests">CodeJam.PerfTests</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected CompetitionConfigAttribute(
	Func<ICompetitionConfig> configFactory
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	configFactory As Func(Of ICompetitionConfig)
)
```

**F#**<br />
``` F#
new : 
        configFactory : Func<ICompetitionConfig> -> CompetitionConfigAttribute
```

<br />

#### Parameters
&nbsp;<dl><dt>configFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="T_CodeJam_PerfTests_Configs_ICompetitionConfig">ICompetitionConfig</a>)<br />Instance of the competition config.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_CompetitionConfigAttribute">CompetitionConfigAttribute Class</a><br /><a href="Overload_CodeJam_PerfTests_CompetitionConfigAttribute__ctor">CompetitionConfigAttribute Overload</a><br /><a href="N_CodeJam_PerfTests">CodeJam.PerfTests Namespace</a><br />