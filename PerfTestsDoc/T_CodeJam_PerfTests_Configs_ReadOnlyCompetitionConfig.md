# ReadOnlyCompetitionConfig Class
 

Wrapper class for readonly competition config.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">BenchmarkDotNet.Configs.ReadOnlyConfig</a><br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.PerfTests.Configs.ReadOnlyCompetitionConfig<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Configs_AssemblyCompetitionConfig">CodeJam.PerfTests.Configs.AssemblyCompetitionConfig</a><br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class ReadOnlyCompetitionConfig : ReadOnlyConfig, 
	ICompetitionConfig, IConfig
```

**VB**<br />
``` VB
Public Class ReadOnlyCompetitionConfig
	Inherits ReadOnlyConfig
	Implements ICompetitionConfig, IConfig
```

**F#**<br />
``` F#
type ReadOnlyCompetitionConfig =  
    class
        inherit ReadOnlyConfig
        interface ICompetitionConfig
        interface IConfig
    end
```

The ReadOnlyCompetitionConfig type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig__ctor">ReadOnlyCompetitionConfig</a></td><td>
Initializes a new instance of the ReadOnlyCompetitionConfig class.</td></tr></table>&nbsp;
<a href="#readonlycompetitionconfig-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_AllowDebugBuilds">AllowDebugBuilds</a></td><td>
Allow debug builds to be used in competitions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_AllowLongRunningBenchmarks">AllowLongRunningBenchmarks</a></td><td>
The analyser should not warn on benchmark runs that take longer than 0.5 sec to complete. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_CompetitionLimitProvider">CompetitionLimitProvider</a></td><td>
Competition limit provider.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_ConcurrentRunBehavior">ConcurrentRunBehavior</a></td><td>
Behavior for concurrent competition runs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_DetailedLogging">DetailedLogging</a></td><td>
Enable detailed logging.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_IgnoreExistingAnnotations">IgnoreExistingAnnotations</a></td><td>
The analyser should ignore existing limit annotations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Configs_ReadOnlyConfig_KeepBenchmarkFiles">KeepBenchmarkFiles</a></td><td>
Determines if all auto-generated files should be kept or removed after running benchmarks.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a></td><td>
Log competition limits.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_MaxRunsAllowed">MaxRunsAllowed</a></td><td>
Total count of reruns allowed. Set this to zero to use default limit of 10 runs. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_PreviousRunLogUri">PreviousRunLogUri</a></td><td>
URI of the log that contains competition limits from previous run(s). Relative paths, absolute paths and web URLs are supported. If <a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a> set to `true`, the annotations will be updated with limits from the log. Set <a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a>`true` to log the limits.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_ReportWarningsAsErrors">ReportWarningsAsErrors</a></td><td>
Report warnings as errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_RerunIfLimitsFailed">RerunIfLimitsFailed</a></td><td>
Rerun competition if competition limits check failed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Configs_ReadOnlyConfig_UnionRule">UnionRule</a></td><td>
Get union rule.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a></td><td>
Try to update source annotations if competition limits check failed.</td></tr></table>&nbsp;
<a href="#readonlycompetitionconfig-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetAnalysers">GetAnalysers</a></td><td>
Get benchmark analysers.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetColumns">GetColumns</a></td><td>
Get benchmark columns.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetDiagnosers">GetDiagnosers</a></td><td>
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
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#readonlycompetitionconfig-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_AsReadOnly">AsReadOnly</a></td><td>
Creates read-only wrapper for the config.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr></table>&nbsp;
<a href="#readonlycompetitionconfig-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs Namespace</a><br /><a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">BenchmarkDotNet.Configs.ReadOnlyConfig</a><br /><a href="T_CodeJam_PerfTests_Configs_ICompetitionConfig">CodeJam.PerfTests.Configs.ICompetitionConfig</a><br />