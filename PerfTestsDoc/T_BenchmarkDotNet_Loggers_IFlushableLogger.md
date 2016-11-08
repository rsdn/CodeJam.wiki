# IFlushableLogger Interface
 

Extension of ILogger interface that supports flush method.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public interface IFlushableLogger : ILogger
```

**VB**<br />
``` VB
Public Interface IFlushableLogger
	Inherits ILogger
```

**F#**<br />
``` F#
type IFlushableLogger =  
    interface
        interface ILogger
    end
```

The IFlushableLogger type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Loggers_IFlushableLogger_Flush">Flush</a></td><td>
Flushes the log.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Write</td><td> (Inherited from ILogger.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>WriteLine()</td><td> (Inherited from ILogger.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>WriteLine(LogKind, String)</td><td> (Inherited from ILogger.)</td></tr></table>&nbsp;
<a href="#iflushablelogger-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine">WriteSeparatorLine()</a></td><td>Overloaded.  
Helper method that writes separator log line.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine_1">WriteSeparatorLine(String)</a></td><td>Overloaded.  
Helper method that writes separator log line.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine_2">WriteSeparatorLine(String, Boolean)</a></td><td>Overloaded.  
Helper method that writes separator log line.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr></table>&nbsp;
<a href="#iflushablelogger-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers Namespace</a><br />