# NUnitCompetitionRunner Class
 

Nunit competition performance tests runner.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CodeJam.PerfTests.Running.Core.CompetitionRunnerBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.PerfTests.Running.Core.NUnitCompetitionRunner<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests.NUnit (in CodeJam.PerfTests.NUnit.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class NUnitCompetitionRunner : CompetitionRunnerBase
```

**VB**<br />
``` VB
Public Class NUnitCompetitionRunner
	Inherits CompetitionRunnerBase
```

**F#**<br />
``` F#
type NUnitCompetitionRunner =  
    class
        inherit CompetitionRunnerBase
    end
```

<br />
The NUnitCompetitionRunner type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner__ctor">NUnitCompetitionRunner</a></td><td>
Initializes a new instance of the NUnitCompetitionRunner class</td></tr></table>&nbsp;
<a href="#nunitcompetitionrunner-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultAdditionalRerunsIfAnnotationsUpdated">DefaultAdditionalRerunsIfAnnotationsUpdated</a></td><td>
Count of additional runs performed after updating source annotations.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultLongRunningBenchmarkLimit">DefaultLongRunningBenchmarkLimit</a></td><td>
Default timing limit to detect long-running benchmarks.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultMaxRerunsIfValidationFailed">DefaultMaxRerunsIfValidationFailed</a></td><td>
Maximum count of retries performed if the limit checking failed.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultMaxRunsAllowed">DefaultMaxRunsAllowed</a></td><td>
Default timing limit to detect too fast benchmarks.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultSkipRunsBeforeApplyingAnnotations">DefaultSkipRunsBeforeApplyingAnnotations</a></td><td>
Count of runs skipped before source annotations will be applied.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultTooFastBenchmarkLimit">DefaultTooFastBenchmarkLimit</a></td><td>
Timing limit for too fast runs.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner_DumpSummaryToHostLogger">DumpSummaryToHostLogger</a></td><td>
Gets a value indicating whether the last run summary should be dumped into host logger.
 (Overrides <a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DumpSummaryToHostLogger">CompetitionRunnerBase.DumpSummaryToHostLogger</a>.)</td></tr></table>&nbsp;
<a href="#nunitcompetitionrunner-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner_CreateHostLogger">CreateHostLogger</a></td><td>
Creates a host logger.
 (Overrides <a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_CreateHostLogger">CompetitionRunnerBase.CreateHostLogger(HostLogMode)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner_GetOutputDirectory">GetOutputDirectory</a></td><td>
Returns output directory that should be used for running the test.
 (Overrides <a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_GetOutputDirectory">CompetitionRunnerBase.GetOutputDirectory(Assembly)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideAnalysers">OverrideAnalysers</a></td><td>
Override competition analysers.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideColumns">OverrideColumns</a></td><td>
Override competition columns.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideDiagnosers">OverrideDiagnosers</a></td><td>
Override competition diagnosers.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideExporters">OverrideExporters</a></td><td>
Override competition exporters.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideJobs">OverrideJobs</a></td><td>
Override competition jobs.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner_OverrideLoggers">OverrideLoggers</a></td><td>
Override competition loggers.
 (Overrides <a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideLoggers">CompetitionRunnerBase.OverrideLoggers(ICompetitionConfig)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideValidators">OverrideValidators</a></td><td>
Override competition validators.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner_ReportAssertionsFailed">ReportAssertionsFailed</a></td><td>
Reports failed assertions to user.
 (Overrides <a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_ReportAssertionsFailed">CompetitionRunnerBase.ReportAssertionsFailed(String, CompetitionState)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner_ReportExecutionErrors">ReportExecutionErrors</a></td><td>
Reports the execution errors to user.
 (Overrides <a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_ReportExecutionErrors">CompetitionRunnerBase.ReportExecutionErrors(String, CompetitionState)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_ReportHostLogger">ReportHostLogger(CompetitionRunnerBase.HostLogger, Summary)</a></td><td>
Reports content of the host logger to user.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner_ReportHostLogger">ReportHostLogger(CompetitionRunnerBase.HostLogger, Summary)</a></td><td>
Reports content of the host logger to user.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner_ReportWarnings">ReportWarnings</a></td><td>
Reports warnings to user.
 (Overrides <a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_ReportWarnings">CompetitionRunnerBase.ReportWarnings(String, CompetitionState)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run">Run(Assembly, ICompetitionConfig)</a></td><td>
Runs all benchmarks defined in the assembly.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run_1">Run(Type, ICompetitionConfig)</a></td><td>
Runs the benchmark.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run_2">Run(Type[], ICompetitionConfig)</a></td><td>
Runs all benchmarks defined in the assembly.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run__1">Run(T)(ICompetitionConfig)</a></td><td>
Runs the benchmark.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run__1_1">Run(T)(T, ICompetitionConfig)</a></td><td>
Runs the benchmark.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#nunitcompetitionrunner-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br /><a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CodeJam.PerfTests.Running.Core.CompetitionRunnerBase</a><br />