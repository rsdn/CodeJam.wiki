# LazySynchronizedStreamLogger Constructor (String, Boolean)
 

Initializes a new instance of the <a href="T_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger">LazySynchronizedStreamLogger</a> class.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public LazySynchronizedStreamLogger(
	string filePath,
	bool append = false
)
```

**VB**<br />
``` VB
Public Sub New ( 
	filePath As String,
	Optional append As Boolean = false
)
```

**F#**<br />
``` F#
new : 
        filePath : string * 
        ?append : bool 
(* Defaults:
        let _append = defaultArg append false
*)
-> LazySynchronizedStreamLogger
```


#### Parameters
&nbsp;<dl><dt>filePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file path for the log.</dd><dt>append (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` the log will be appended to existing file; if `false` the log wil be overwritten.</dd></dl>

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger">LazySynchronizedStreamLogger Class</a><br /><a href="Overload_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger__ctor">LazySynchronizedStreamLogger Overload</a><br /><a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers Namespace</a><br />