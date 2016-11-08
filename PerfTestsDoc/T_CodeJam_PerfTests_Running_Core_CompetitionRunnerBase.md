# CompetitionRunnerBase Class
 

Base class for competition benchmark runners


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.PerfTests.Running.Core.CompetitionRunnerBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_ConsoleCompetitionRunner">CodeJam.PerfTests.Running.Core.ConsoleCompetitionRunner</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_MSTestCompetitionRunner">CodeJam.PerfTests.Running.Core.MSTestCompetitionRunner</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner">CodeJam.PerfTests.Running.Core.NUnitCompetitionRunner</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_XunitCompetitionRunner">CodeJam.PerfTests.Running.Core.XunitCompetitionRunner</a><br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class CompetitionRunnerBase
```

**VB**<br />
``` VB
Public MustInherit Class CompetitionRunnerBase
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type CompetitionRunnerBase =  class end
```

<br />
The CompetitionRunnerBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase__ctor">CompetitionRunnerBase</a></td><td>
Initializes a new instance of the CompetitionRunnerBase class</td></tr></table>&nbsp;
<a href="#competitionrunnerbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultAdditionalRerunsIfAnnotationsUpdated">DefaultAdditionalRerunsIfAnnotationsUpdated</a></td><td>
Count of additional runs performed after updating source annotations.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultLongRunningBenchmarkLimit">DefaultLongRunningBenchmarkLimit</a></td><td>
Default timing limit to detect long-running benchmarks.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultMaxRerunsIfValidationFailed">DefaultMaxRerunsIfValidationFailed</a></td><td>
Maximum count of retries performed if the limit checking failed.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultMaxRunsAllowed">DefaultMaxRunsAllowed</a></td><td>
Default timing limit to detect too fast benchmarks.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultSkipRunsBeforeApplyingAnnotations">DefaultSkipRunsBeforeApplyingAnnotations</a></td><td>
Count of runs skipped before source annotations will be applied.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DefaultTooFastBenchmarkLimit">DefaultTooFastBenchmarkLimit</a></td><td>
Timing limit for too fast runs.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_DumpSummaryToHostLogger">DumpSummaryToHostLogger</a></td><td>
Gets a value indicating whether the last run summary should be dumped into host logger.</td></tr></table>&nbsp;
<a href="#competitionrunnerbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_CreateHostLogger">CreateHostLogger</a></td><td>
Creates a host logger.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_GetOutputDirectory">GetOutputDirectory</a></td><td>
Returns output directory that should be used for running the test.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideAnalysers">OverrideAnalysers</a></td><td>
Override competition analysers.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideColumns">OverrideColumns</a></td><td>
Override competition columns.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideDiagnosers">OverrideDiagnosers</a></td><td>
Override competition diagnosers.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideExporters">OverrideExporters</a></td><td>
Override competition exporters.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideJobs">OverrideJobs</a></td><td>
Override competition jobs.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideLoggers">OverrideLoggers</a></td><td>
Override competition loggers.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_OverrideValidators">OverrideValidators</a></td><td>
Override competition validators.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_ReportAssertionsFailed">ReportAssertionsFailed</a></td><td>
Reports failed assertions to user.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_ReportExecutionErrors">ReportExecutionErrors</a></td><td>
Reports the execution errors to user.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_ReportHostLogger">ReportHostLogger</a></td><td>
Reports content of the host logger to user.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_ReportWarnings">ReportWarnings</a></td><td>
Reports warnings to user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run">Run(Assembly, ICompetitionConfig)</a></td><td>
Runs all benchmarks defined in the assembly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run_1">Run(Type, ICompetitionConfig)</a></td><td>
Runs the benchmark.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run_2">Run(Type[], ICompetitionConfig)</a></td><td>
Runs all benchmarks defined in the assembly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run__1">Run(T)(ICompetitionConfig)</a></td><td>
Runs the benchmark.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_Run__1_1">Run(T)(T, ICompetitionConfig)</a></td><td>
Runs the benchmark.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#competitionrunnerbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />