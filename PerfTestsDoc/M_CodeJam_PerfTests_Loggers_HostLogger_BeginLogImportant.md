# HostLogger.BeginLogImportant Method 
 

All messages within the scope will be passed to the log.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IDisposable BeginLogImportant(
	IConfig config
)
```

**VB**<br />
``` VB
Public Shared Function BeginLogImportant ( 
	config As IConfig
) As IDisposable
```

**F#**<br />
``` F#
static member BeginLogImportant : 
        config : IConfig -> IDisposable 

```

<br />

#### Parameters
&nbsp;<dl><dt>config</dt><dd>Type: IConfig<br />Config with loggers.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />Disposable to mark the scope completion.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger Class</a><br /><a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers Namespace</a><br />