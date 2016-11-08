# BenchmarkHelpers.SetAffinity Method 
 

Changes the cpu affinity of the process.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static void SetAffinity(
	this Process process,
	IntPtr processorAffinity,
	ILogger logger
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub SetAffinity ( 
	process As Process,
	processorAffinity As IntPtr,
	logger As ILogger
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member SetAffinity : 
        process : Process * 
        processorAffinity : IntPtr * 
        logger : ILogger -> unit 

```


#### Parameters
&nbsp;<dl><dt>process</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">System.Diagnostics.Process</a><br />The target process.</dd><dt>processorAffinity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The processor affinity.</dd><dt>logger</dt><dd>Type: ILogger<br />The logger.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />