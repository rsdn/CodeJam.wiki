# ManualCompetitionConfig Class
 

Class for competition config config creation


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;ManualConfig<br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.PerfTests.Configs.ManualCompetitionConfig<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class ManualCompetitionConfig : ManualConfig, 
	ICompetitionConfig, IConfig
```

**VB**<br />
``` VB
Public NotInheritable Class ManualCompetitionConfig
	Inherits ManualConfig
	Implements ICompetitionConfig, IConfig
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ManualCompetitionConfig =  
    class
        inherit ManualConfig
        interface ICompetitionConfig
        interface IConfig
    end
```

The ManualCompetitionConfig type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Configs_ManualCompetitionConfig__ctor">ManualCompetitionConfig()</a></td><td>
Initializes a new instance of the ManualCompetitionConfig class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Configs_ManualCompetitionConfig__ctor_1">ManualCompetitionConfig(IConfig)</a></td><td>
Initializes a new instance of the ManualCompetitionConfig class.</td></tr></table>&nbsp;
<a href="#manualcompetitionconfig-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_AllowDebugBuilds">AllowDebugBuilds</a></td><td>
Allow debug builds to be used in competitions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_AllowLongRunningBenchmarks">AllowLongRunningBenchmarks</a></td><td>
The analyser should not warn on benchmark runs that take longer than 0.5 sec to complete. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_CompetitionLimitProvider">CompetitionLimitProvider</a></td><td>
Competition limit provider.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_ConcurrentRunBehavior">ConcurrentRunBehavior</a></td><td>
Behavior for concurrent competition runs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_DetailedLogging">DetailedLogging</a></td><td>
Enable detailed logging.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_IgnoreExistingAnnotations">IgnoreExistingAnnotations</a></td><td>
The analyser should ignore existing limit annotations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>KeepBenchmarkFiles</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a></td><td>
Log competition limits.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_MaxRunsAllowed">MaxRunsAllowed</a></td><td>
Total count of reruns allowed. Set this to zero to use default limit of 10 runs. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_PreviousRunLogUri">PreviousRunLogUri</a></td><td>
URI of the log that contains competition limits from previous run(s). Relative paths, absolute paths and web URLs are supported. If <a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a> set to `true`, the annotations will be updated with limits from the log. Set <a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a>`true` to log the limits.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_ReportWarningsAsErrors">ReportWarningsAsErrors</a></td><td>
Report warnings as errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_RerunIfLimitsFailed">RerunIfLimitsFailed</a></td><td>
Rerun competition if competition limits check failed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>UnionRule</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ManualCompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a></td><td>
Try to update source annotations if competition limits check failed.</td></tr></table>&nbsp;
<a href="#manualcompetitionconfig-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Add(IColumn[])</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Add(IExporter[])</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Add(ILogger[])</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Add(IDiagnoser[])</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Add(IAnalyser[])</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Add(IValidator[])</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Add(IJob[])</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Configs_ManualCompetitionConfig_Add">Add(IConfig)</a></td><td>
Fills properties from the specified config.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Configs_ManualCompetitionConfig_AsReadOnly">AsReadOnly</a></td><td>
Returns read-only wrapper for the config.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetAnalysers</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetColumns</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetDiagnosers</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetExporters</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetJobs</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetLoggers</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetOrderProvider</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetValidators</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Set</td><td> (Inherited from ManualConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#manualcompetitionconfig-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_AsReadOnly">AsReadOnly</a></td><td>
Creates read-only wrapper for the config.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr></table>&nbsp;
<a href="#manualcompetitionconfig-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs Namespace</a><br />