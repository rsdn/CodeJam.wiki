# ICompetitionConfig Interface
 

Competition config.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public interface ICompetitionConfig : IConfig
```

**VB**<br />
``` VB
Public Interface ICompetitionConfig
	Inherits IConfig
```

**F#**<br />
``` F#
type ICompetitionConfig =  
    interface
        interface IConfig
    end
```

The ICompetitionConfig type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_AllowDebugBuilds">AllowDebugBuilds</a></td><td>
Allow debug builds to be used in competitions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_AllowLongRunningBenchmarks">AllowLongRunningBenchmarks</a></td><td>
The analyser should not warn on benchmark runs that take longer than 0.5 sec to complete. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_CompetitionLimitProvider">CompetitionLimitProvider</a></td><td>
Competition limit provider.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_ConcurrentRunBehavior">ConcurrentRunBehavior</a></td><td>
Behavior for concurrent competition runs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_DetailedLogging">DetailedLogging</a></td><td>
Enable detailed logging.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_IgnoreExistingAnnotations">IgnoreExistingAnnotations</a></td><td>
The analyser should ignore existing limit annotations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>KeepBenchmarkFiles</td><td> (Inherited from IConfig.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a></td><td>
Log competition limits.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_MaxRunsAllowed">MaxRunsAllowed</a></td><td>
Total count of reruns allowed. Set this to zero to use default limit of 10 runs. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_PreviousRunLogUri">PreviousRunLogUri</a></td><td>
URI of the log that contains competition limits from previous run(s). Relative paths, absolute paths and web URLs are supported. If <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a> set to `true`, the annotations will be updated with limits from the log. Set <a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a>`true` to log the limits.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_ReportWarningsAsErrors">ReportWarningsAsErrors</a></td><td>
Report warnings as errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_RerunIfLimitsFailed">RerunIfLimitsFailed</a></td><td>
Rerun competition if competition limits check failed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>UnionRule</td><td> (Inherited from IConfig.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ICompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a></td><td>
Try to update source annotations if competition limits check failed.</td></tr></table>&nbsp;
<a href="#icompetitionconfig-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetAnalysers</td><td> (Inherited from IConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetColumns</td><td> (Inherited from IConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetDiagnosers</td><td> (Inherited from IConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetExporters</td><td> (Inherited from IConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetJobs</td><td> (Inherited from IConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetLoggers</td><td> (Inherited from IConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetOrderProvider</td><td> (Inherited from IConfig.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetValidators</td><td> (Inherited from IConfig.)</td></tr></table>&nbsp;
<a href="#icompetitionconfig-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_AsReadOnly">AsReadOnly</a></td><td>
Creates read-only wrapper for the config.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr></table>&nbsp;
<a href="#icompetitionconfig-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs Namespace</a><br />