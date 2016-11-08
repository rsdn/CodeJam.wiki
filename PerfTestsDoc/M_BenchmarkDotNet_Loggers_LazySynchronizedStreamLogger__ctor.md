# LazySynchronizedStreamLogger Constructor (Func(TextWriter))
 

Initializes a new instance of the <a href="T_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger">LazySynchronizedStreamLogger</a> class.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public LazySynchronizedStreamLogger(
	Func<TextWriter> writerFactory
)
```

**VB**<br />
``` VB
Public Sub New ( 
	writerFactory As Func(Of TextWriter)
)
```

**F#**<br />
``` F#
new : 
        writerFactory : Func<TextWriter> -> LazySynchronizedStreamLogger
```


#### Parameters
&nbsp;<dl><dt>writerFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a>)<br />Factory method for the writer the log output will be redirected.</dd></dl>

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger">LazySynchronizedStreamLogger Class</a><br /><a href="Overload_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger__ctor">LazySynchronizedStreamLogger Overload</a><br /><a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers Namespace</a><br />