# LazySynchronizedStreamLogger.WriteLine Method (LogKind, String)
 

Write the line.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public void WriteLine(
	LogKind logKind,
	string text
)
```

**VB**<br />
``` VB
Public Sub WriteLine ( 
	logKind As LogKind,
	text As String
)
```

**F#**<br />
``` F#
abstract WriteLine : 
        logKind : LogKind * 
        text : string -> unit 
override WriteLine : 
        logKind : LogKind * 
        text : string -> unit 
```


#### Parameters
&nbsp;<dl><dt>logKind</dt><dd>Type: LogKind<br />Kind of text.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to write.</dd></dl>

#### Implements
ILogger.WriteLine(LogKind, String)<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger">LazySynchronizedStreamLogger Class</a><br /><a href="Overload_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger_WriteLine">WriteLine Overload</a><br /><a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers Namespace</a><br />