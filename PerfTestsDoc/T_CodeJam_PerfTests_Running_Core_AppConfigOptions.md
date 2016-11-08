# AppConfigOptions Class
 

Assembly-level options for the <a href="T_CodeJam_PerfTests_Configs_AssemblyCompetitionConfig">AssemblyCompetitionConfig</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.PerfTests.Running.Core.AppConfigOptions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class AppConfigOptions
```

**VB**<br />
``` VB
Public Class AppConfigOptions
```

**F#**<br />
``` F#
type AppConfigOptions =  class end
```

<br />
The AppConfigOptions type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_AppConfigOptions__ctor">AppConfigOptions</a></td><td>
Initializes a new instance of the AppConfigOptions class</td></tr></table>&nbsp;
<a href="#appconfigoptions-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_AnnotateOnRun">AnnotateOnRun</a></td><td>
Enables <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a> option.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_IgnoreExistingAnnotations">IgnoreExistingAnnotations</a></td><td>
Enables <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_IgnoreExistingAnnotations">IgnoreExistingAnnotations</a> option. If set to `true` the <a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_PreviousRunLogUri">PreviousRunLogUri</a> value will be ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_Loggers">Loggers</a></td><td>
Assembly-level loggers that should be used. Check the <a href="T_CodeJam_PerfTests_Running_Core_AppConfigLoggers">AppConfigLoggers</a> for possible values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_PreviousRunLogUri">PreviousRunLogUri</a></td><td>
Sets the <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_PreviousRunLogUri">PreviousRunLogUri</a> to the specified value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_ReportWarningsAsErrors">ReportWarningsAsErrors</a></td><td>
Enables <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_ReportWarningsAsErrors">ReportWarningsAsErrors</a> option.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_TargetPlatform">TargetPlatform</a></td><td>
Target platform for the competition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_TroubleshootingMode">TroubleshootingMode</a></td><td>
Enables <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_DetailedLogging">DetailedLogging</a> and <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_AllowDebugBuilds">AllowDebugBuilds</a> options. Adds the <a href="T_CodeJam_PerfTests_Exporters_TimingsExporter">TimingsExporter</a> exporter. Also, the <a href="P_CodeJam_PerfTests_Running_Core_AppConfigOptions_Loggers">Loggers</a> will be threated as if set to .</td></tr></table>&nbsp;
<a href="#appconfigoptions-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#appconfigoptions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />