# BenchmarkHelpers.CaptureConsoleOutput Method 
 

Sets the console output in a thread-safe manner. WARNING: DO use only this method to override the output. Job will fail otherwise.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IDisposable CaptureConsoleOutput(
	TextWriter output
)
```

**VB**<br />
``` VB
Public Shared Function CaptureConsoleOutput ( 
	output As TextWriter
) As IDisposable
```

**F#**<br />
``` F#
static member CaptureConsoleOutput : 
        output : TextWriter -> IDisposable 

```


#### Parameters
&nbsp;<dl><dt>output</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />The new console output.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br /><a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> to restore the output

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />