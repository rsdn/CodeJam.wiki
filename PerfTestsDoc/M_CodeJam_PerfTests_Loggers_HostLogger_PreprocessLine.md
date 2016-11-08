# HostLogger.PreprocessLine Method 
 

Handles well-known prefixes for the line.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected virtual bool PreprocessLine(
	string text
)
```

**VB**<br />
``` VB
Protected Overridable Function PreprocessLine ( 
	text As String
) As Boolean
```

**F#**<br />
``` F#
abstract PreprocessLine : 
        text : string -> bool 
override PreprocessLine : 
        text : string -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text of the log line.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the line should be written.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger Class</a><br /><a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers Namespace</a><br />