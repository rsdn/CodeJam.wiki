# InProcessToolchain Class
 

A toolchain to run the benchmarks in-process.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;BenchmarkDotNet.Toolchains.InProcess.InProcessToolchain<br />
**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class InProcessToolchain : IToolchain
```

**VB**<br />
``` VB
Public NotInheritable Class InProcessToolchain
	Implements IToolchain
```

**F#**<br />
``` F#
[<SealedAttribute>]
type InProcessToolchain =  
    class
        interface IToolchain
    end
```

The InProcessToolchain type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Toolchains_InProcess_InProcessToolchain_Builder">Builder</a></td><td>
The builder.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Toolchains_InProcess_InProcessToolchain_Executor">Executor</a></td><td>
The executor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Toolchains_InProcess_InProcessToolchain_Generator">Generator</a></td><td>
The generator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Toolchains_InProcess_InProcessToolchain_Name">Name</a></td><td>
Name of the toolchain.</td></tr></table>&nbsp;
<a href="#inprocesstoolchain-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Toolchains_InProcess_InProcessToolchain_IsSupported">IsSupported</a></td><td>
Determines whether the specified benchmark is supported.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#inprocesstoolchain-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_BenchmarkDotNet_Toolchains_InProcess_InProcessToolchain_DontLogOutput">DontLogOutput</a></td><td>
The default toolchain instance.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_BenchmarkDotNet_Toolchains_InProcess_InProcessToolchain_Instance">Instance</a></td><td>
The default toolchain instance.</td></tr></table>&nbsp;
<a href="#inprocesstoolchain-class">Back to Top</a>

## See Also


#### Reference
<a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess Namespace</a><br />IToolchain<br />