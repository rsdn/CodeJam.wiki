# ReadOnlyConfig Class
 

Wrapper class for readonly config.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;BenchmarkDotNet.Configs.ReadOnlyConfig<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">CodeJam.PerfTests.Configs.ReadOnlyCompetitionConfig</a><br />
**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class ReadOnlyConfig : IConfig
```

**VB**<br />
``` VB
Public Class ReadOnlyConfig
	Implements IConfig
```

**F#**<br />
``` F#
type ReadOnlyConfig =  
    class
        interface IConfig
    end
```

The ReadOnlyConfig type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig__ctor">ReadOnlyConfig</a></td><td>
Initializes a new instance of the ReadOnlyConfig class.</td></tr></table>&nbsp;
<a href="#readonlyconfig-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Configs_ReadOnlyConfig_KeepBenchmarkFiles">KeepBenchmarkFiles</a></td><td>
Determines if all auto-generated files should be kept or removed after running benchmarks.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Configs_ReadOnlyConfig_UnionRule">UnionRule</a></td><td>
Get union rule.</td></tr></table>&nbsp;
<a href="#readonlyconfig-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetAnalysers">GetAnalysers</a></td><td>
Get benchmark analysers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetColumns">GetColumns</a></td><td>
Get benchmark columns.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetDiagnosers">GetDiagnosers</a></td><td>
Get benchmark diagnosers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetExporters">GetExporters</a></td><td>
Get benchmark exporters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetJobs">GetJobs</a></td><td>
Get benchmark jobs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetLoggers">GetLoggers</a></td><td>
Get benchmark loggers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetOrderProvider">GetOrderProvider</a></td><td>
Get order provider.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Configs_ReadOnlyConfig_GetValidators">GetValidators</a></td><td>
Get benchmark validators.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#readonlyconfig-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_AsReadOnly">AsReadOnly</a></td><td>
Creates read-only wrapper for the config.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr></table>&nbsp;
<a href="#readonlyconfig-class">Back to Top</a>

## See Also


#### Reference
<a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs Namespace</a><br />IConfig<br />