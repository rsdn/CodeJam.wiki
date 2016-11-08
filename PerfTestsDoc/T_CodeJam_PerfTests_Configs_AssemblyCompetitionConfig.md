# AssemblyCompetitionConfig Class
 

Competition config that can be configured via app.config Check the <a href="T_CodeJam_PerfTests_Running_Core_AppConfigOptions">AppConfigOptions</a> for settings avaliable.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">BenchmarkDotNet.Configs.ReadOnlyConfig</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">CodeJam.PerfTests.Configs.ReadOnlyCompetitionConfig</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.PerfTests.Configs.AssemblyCompetitionConfig<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class AssemblyCompetitionConfig : ReadOnlyCompetitionConfig
```

**VB**<br />
``` VB
Public NotInheritable Class AssemblyCompetitionConfig
	Inherits ReadOnlyCompetitionConfig
```

**F#**<br />
``` F#
[<SealedAttribute>]
type AssemblyCompetitionConfig =  
    class
        inherit ReadOnlyCompetitionConfig
    end
```

The AssemblyCompetitionConfig type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Configs_AssemblyCompetitionConfig__ctor">AssemblyCompetitionConfig</a></td><td>
Initializes a new instance of the AssemblyCompetitionConfig class.</td></tr></table>&nbsp;
<a href="#assemblycompetitionconfig-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_AllowDebugBuilds">AllowDebugBuilds</a></td><td>
Allow debug builds to be used in competitions.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_AllowLongRunningBenchmarks">AllowLongRunningBenchmarks</a></td><td>
The analyser should not warn on benchmark runs that take longer than 0.5 sec to complete. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_CompetitionLimitProvider">CompetitionLimitProvider</a></td><td>
Competition limit provider.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_ConcurrentRunBehavior">ConcurrentRunBehavior</a></td><td>
Behavior for concurrent competition runs.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_DetailedLogging">DetailedLogging</a></td><td>
Enable detailed logging.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_IgnoreExistingAnnotations">IgnoreExistingAnnotations</a></td><td>
The analyser should ignore existing limit annotations.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Configs_ReadOnlyConfig_KeepBenchmarkFiles">KeepBenchmarkFiles</a></td><td>
Determines if all auto-generated files should be kept or removed after running benchmarks.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a></td><td>
Log competition limits.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_MaxRunsAllowed">MaxRunsAllowed</a></td><td>
Total count of reruns allowed. Set this to zero to use default limit of 10 runs. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_PreviousRunLogUri">PreviousRunLogUri</a></td><td>
URI of the log that contains competition limits from previous run(s). Relative paths, absolute paths and web URLs are supported. If <a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a> set to `true`, the annotations will be updated with limits from the log. Set <a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a>`true` to log the limits.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_ReportWarningsAsErrors">ReportWarningsAsErrors</a></td><td>
Report warnings as errors.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_RerunIfLimitsFailed">RerunIfLimitsFailed</a></td><td>
Rerun competition if competition limits check failed.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_PerfTests_Configs_AssemblyCompetitionConfig_RunConfig">RunConfig</a></td><td>
Returns competition config for calling assembly.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Configs_ReadOnlyConfig_UnionRule">UnionRule</a></td><td>
Get union rule.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a></td><td>
Try to update source annotations if competition limits check failed.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr></table>&nbsp;
<a href="#assemblycompetitionconfig-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetAnalysers">GetAnalysers</a></td><td>
Get benchmark analysers.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetColumns">GetColumns</a></td><td>
Get benchmark columns.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Configs_AssemblyCompetitionConfig_GetConfigForAssembly">GetConfigForAssembly</a></td><td>
Returns competition config for the assembly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetDiagnosers">GetDiagnosers</a></td><td>
Get benchmark diagnosers.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetExporters">GetExporters</a></td><td>
Get benchmark exporters.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetJobs">GetJobs</a></td><td>
Get benchmark jobs.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetLoggers">GetLoggers</a></td><td>
Get benchmark loggers.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetOrderProvider">GetOrderProvider</a></td><td>
Get order provider.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetValidators">GetValidators</a></td><td>
Get benchmark validators.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#assemblycompetitionconfig-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs Namespace</a><br />