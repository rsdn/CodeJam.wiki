# CompetitionHelpers Class
 

Reusable API for performance tests.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.PerfTests.CompetitionHelpers<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests">CodeJam.PerfTests</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class CompetitionHelpers
```

**VB**<br />
``` VB
Public NotInheritable Class CompetitionHelpers
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type CompetitionHelpers =  class end
```

<br />
The CompetitionHelpers type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_CompetitionHelpers_CreateDefaultConfig">CreateDefaultConfig</a></td><td>
Helper for custom configs: configuration that should be used for new performance tests.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_CompetitionHelpers_CreateDefaultConfigAnnotate">CreateDefaultConfigAnnotate</a></td><td>
Helper for custom configs: creates configuration that should be used for new performance tests. Automatically annotates the source with new timing limits.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_CompetitionHelpers_CreateDefaultConfigReannotate">CreateDefaultConfigReannotate</a></td><td>
Helper for custom configs: creates configuration that should be used in case the existing limits should be ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_CompetitionHelpers_CreateDefaultJob">CreateDefaultJob</a></td><td>
Helper for custom configs: creates default job for the config.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_CompetitionHelpers_Delay">Delay</a></td><td>
Default delay implementation. Performs delay for specified number of cycles.</td></tr></table>&nbsp;
<a href="#competitionhelpers-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_CompetitionHelpers_DefaultConfig">DefaultConfig</a></td><td>
Default configuration that should be used for most performance tests.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_CompetitionHelpers_DefaultConfigAnnotate">DefaultConfigAnnotate</a></td><td>
Configuration that should be used for new performance tests. Automatically annotates the source with new timing limits.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_CompetitionHelpers_DefaultConfigReannotate">DefaultConfigReannotate</a></td><td>
Configuration that should be used in case the existing limits should be ignored.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_CompetitionHelpers_DefaultCount">DefaultCount</a></td><td>
Default count for performance test loops.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_CompetitionHelpers_PerfTestCategory">PerfTestCategory</a></td><td>
Default category prefix for performance tests.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_CompetitionHelpers_TemporarilyExcludedReason">TemporarilyExcludedReason</a></td><td>
Default explanation for bad performance tests.</td></tr></table>&nbsp;
<a href="#competitionhelpers-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests">CodeJam.PerfTests Namespace</a><br />