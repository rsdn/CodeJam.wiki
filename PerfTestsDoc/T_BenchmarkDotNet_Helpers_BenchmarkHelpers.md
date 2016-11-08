# BenchmarkHelpers Class
 

Helper methods for benchmark infrastructure.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;BenchmarkDotNet.Helpers.BenchmarkHelpers<br />
**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class BenchmarkHelpers
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class BenchmarkHelpers
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type BenchmarkHelpers =  class end
```

The BenchmarkHelpers type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_AsReadOnly">AsReadOnly</a></td><td>
Creates read-only wrapper for the config.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_CaptureConsoleOutput">CaptureConsoleOutput</a></td><td>
Sets the console output in a thread-safe manner. WARNING: DO use only this method to override the output. Job will fail otherwise.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_ConsoleDoneWaitForConfirmation">ConsoleDoneWaitForConfirmation</a></td><td>
Reports that work is completed and asks user to press any key to continue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_GetBenchmarkTypes">GetBenchmarkTypes</a></td><td>
Get benchmark types defined in the assembly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_GetExecutionOrderBenchmarks">GetExecutionOrderBenchmarks</a></td><td>
Returns benchmarks for the summary sorted by execution order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_GetJobs">GetJobs</a></td><td>
Returns jobs from the benchmarks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_GetShortAssemblyQualifiedName">GetShortAssemblyQualifiedName</a></td><td>
Gets the short form of assembly qualified type name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_GetSummaryOrderBenchmarks">GetSummaryOrderBenchmarks</a></td><td>
Returns benchmarks for the summary sorted by display order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_IsDebugAssembly">IsDebugAssembly</a></td><td>
Checks that the assembly is build in debug mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_ParseConfigurationSection__1">ParseConfigurationSection(TSection)(String, IEnumerable(Assembly))</a></td><td>
Retuns configuration section from app.config or (if none) from first of the *fallbackAssemblies* that have the section in its config.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_ParseConfigurationSection__1_1">ParseConfigurationSection(TSection)(String, Assembly[])</a></td><td>
Retuns configuration section from app.config or (if none) from first of the *fallbackAssemblies* that have the section in its config.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_SetAffinity">SetAffinity</a></td><td>
Changes the cpu affinity of the process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_SetPriority">SetPriority</a></td><td>
Changes the priority of the process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_TotalNanoseconds">TotalNanoseconds</a></td><td>
Gets the value of the current TimeSpan structure expressed in nanoseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_TryGetBaseline">TryGetBaseline</a></td><td>
Returns the baseline for the benchmark.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_TryGetBenchmarkReport">TryGetBenchmarkReport</a></td><td>
Returns the report for the benchmark or `null` if there's no report.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_TryGetMetadataAttribute__1">TryGetMetadataAttribute(TAttribute)</a></td><td>
Performs search for metadata attribute in the following order: * type attributes * container type attributes (if the *type* is nested type) * assembly attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_TryGetTextFromUri">TryGetTextFromUri(String)</a></td><td>
Tries to obtain text from the given URI.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_TryGetTextFromUri_1">TryGetTextFromUri(String, Nullable(TimeSpan))</a></td><td>
Tries to obtain text from the given URI.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteFileContent">WriteFileContent</a></td><td>
Writes file content without empty line at the end.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine">WriteSeparatorLine(ILogger)</a></td><td>
Helper method that writes separator log line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine_1">WriteSeparatorLine(ILogger, String)</a></td><td>
Helper method that writes separator log line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine_2">WriteSeparatorLine(ILogger, String, Boolean)</a></td><td>
Helper method that writes separator log line.</td></tr></table>&nbsp;
<a href="#benchmarkhelpers-class">Back to Top</a>

## See Also


#### Reference
<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />