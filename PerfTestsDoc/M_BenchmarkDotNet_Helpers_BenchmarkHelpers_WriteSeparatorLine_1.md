# BenchmarkHelpers.WriteSeparatorLine Method (ILogger, String)
 

Helper method that writes separator log line.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static void WriteSeparatorLine(
	this ILogger logger,
	string header
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub WriteSeparatorLine ( 
	logger As ILogger,
	header As String
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WriteSeparatorLine : 
        logger : ILogger * 
        header : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>logger</dt><dd>Type: ILogger<br />The logger.</dd><dt>header</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The separator line text.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type ILogger. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="Overload_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine">WriteSeparatorLine Overload</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />