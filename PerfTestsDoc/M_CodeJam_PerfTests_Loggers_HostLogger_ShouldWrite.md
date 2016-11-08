# HostLogger.ShouldWrite Method 
 

Checks if the line should be written.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected virtual bool ShouldWrite(
	LogKind logKind
)
```

**VB**<br />
``` VB
Protected Overridable Function ShouldWrite ( 
	logKind As LogKind
) As Boolean
```

**F#**<br />
``` F#
abstract ShouldWrite : 
        logKind : LogKind -> bool 
override ShouldWrite : 
        logKind : LogKind -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>logKind</dt><dd>Type: LogKind<br />The kind of log message.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the line should be written.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger Class</a><br /><a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers Namespace</a><br />