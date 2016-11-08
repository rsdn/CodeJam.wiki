# HostLogger.WriteLine Method (LogKind, String)
 

Write the line.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public virtual void WriteLine(
	LogKind logKind,
	string text
)
```

**VB**<br />
``` VB
Public Overridable Sub WriteLine ( 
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
<a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger Class</a><br /><a href="Overload_CodeJam_PerfTests_Loggers_HostLogger_WriteLine">WriteLine Overload</a><br /><a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers Namespace</a><br />