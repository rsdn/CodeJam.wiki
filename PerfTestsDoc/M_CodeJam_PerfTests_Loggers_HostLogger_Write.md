# HostLogger.Write Method 
 

Write the text.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public virtual void Write(
	LogKind logKind,
	string text
)
```

**VB**<br />
``` VB
Public Overridable Sub Write ( 
	logKind As LogKind,
	text As String
)
```

**F#**<br />
``` F#
abstract Write : 
        logKind : LogKind * 
        text : string -> unit 
override Write : 
        logKind : LogKind * 
        text : string -> unit 
```


#### Parameters
&nbsp;<dl><dt>logKind</dt><dd>Type: LogKind<br />Kind of text.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to write.</dd></dl>

#### Implements
ILogger.Write(LogKind, String)<br />

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger Class</a><br /><a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers Namespace</a><br />