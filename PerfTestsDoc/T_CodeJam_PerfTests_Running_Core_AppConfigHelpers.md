# AppConfigHelpers Class
 

Helpers for assembly-level options


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.PerfTests.Running.Core.AppConfigHelpers<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class AppConfigHelpers
```

**VB**<br />
``` VB
Public NotInheritable Class AppConfigHelpers
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type AppConfigHelpers =  class end
```

<br />
The AppConfigHelpers type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Running_Core_AppConfigHelpers_CreateAppCompetitionConfig">CreateAppCompetitionConfig</a></td><td>
Reusable factory method for the config.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Running_Core_AppConfigHelpers_GetAppConfigOptions">GetAppConfigOptions</a></td><td>
Reads assembly level options config section.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Running_Core_AppConfigHelpers_GetDetailedLogger">GetDetailedLogger</a></td><td>
Helper for custom configs: creates detailed logger for current assembly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Running_Core_AppConfigHelpers_GetImportantOnlyLogger">GetImportantOnlyLogger</a></td><td>
Helper for custom configs: creates important info logger for current assembly.</td></tr></table>&nbsp;
<a href="#appconfighelpers-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Running_Core_AppConfigHelpers_DetailedLogSuffix">DetailedLogSuffix</a></td><td>
The detailed log extension suffix. Can be used as a condition for CI build artifacts</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Running_Core_AppConfigHelpers_ImportantOnlyLogSuffix">ImportantOnlyLogSuffix</a></td><td>
The important only log extension suffix. Can be used as a condition for CI build artifacts</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Running_Core_AppConfigHelpers_SectionName">SectionName</a></td><td>
Name of the config section.</td></tr></table>&nbsp;
<a href="#appconfighelpers-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />