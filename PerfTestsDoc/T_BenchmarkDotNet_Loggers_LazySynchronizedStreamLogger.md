# LazySynchronizedStreamLogger Class
 

Implementation of ILogger that supports lazy initialization and prevents output interleaving.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;BenchmarkDotNet.Loggers.LazySynchronizedStreamLogger<br />
**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class LazySynchronizedStreamLogger : IFlushableLogger, 
	ILogger
```

**VB**<br />
``` VB
Public NotInheritable Class LazySynchronizedStreamLogger
	Implements IFlushableLogger, ILogger
```

**F#**<br />
``` F#
[<SealedAttribute>]
type LazySynchronizedStreamLogger =  
    class
        interface IFlushableLogger
        interface ILogger
    end
```

The LazySynchronizedStreamLogger type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger__ctor">LazySynchronizedStreamLogger(Func(TextWriter))</a></td><td>
Initializes a new instance of the LazySynchronizedStreamLogger class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger__ctor_1">LazySynchronizedStreamLogger(String, Boolean)</a></td><td>
Initializes a new instance of the LazySynchronizedStreamLogger class.</td></tr></table>&nbsp;
<a href="#lazysynchronizedstreamlogger-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger_Flush">Flush</a></td><td>
Flushes the log.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger_Write">Write</a></td><td>
Write the text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger_WriteLine">WriteLine()</a></td><td>
Write empty line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Loggers_LazySynchronizedStreamLogger_WriteLine_1">WriteLine(LogKind, String)</a></td><td>
Write the line.</td></tr></table>&nbsp;
<a href="#lazysynchronizedstreamlogger-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine">WriteSeparatorLine()</a></td><td>Overloaded.  
Helper method that writes separator log line.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine_1">WriteSeparatorLine(String)</a></td><td>Overloaded.  
Helper method that writes separator log line.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine_2">WriteSeparatorLine(String, Boolean)</a></td><td>Overloaded.  
Helper method that writes separator log line.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr></table>&nbsp;
<a href="#lazysynchronizedstreamlogger-class">Back to Top</a>

## See Also


#### Reference
<a href="N_BenchmarkDotNet_Loggers">BenchmarkDotNet.Loggers Namespace</a><br />ILogger<br />