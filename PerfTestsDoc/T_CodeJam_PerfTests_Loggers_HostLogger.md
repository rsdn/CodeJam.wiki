# HostLogger Class
 

Basic logger implementation for unit test runners


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.PerfTests.Loggers.HostLogger<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_HostLogger">CodeJam.PerfTests.Running.Core.CompetitionRunnerBase.HostLogger</a><br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class HostLogger : IFlushableLogger, ILogger
```

**VB**<br />
``` VB
Public Class HostLogger
	Implements IFlushableLogger, ILogger
```

**F#**<br />
``` F#
type HostLogger =  
    class
        interface IFlushableLogger
        interface ILogger
    end
```

The HostLogger type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger__ctor">HostLogger</a></td><td>
Initializes a new instance of the HostLogger class.</td></tr></table>&nbsp;
<a href="#hostlogger-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Loggers_HostLogger_LogMode">LogMode</a></td><td>
Host logging mode.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Loggers_HostLogger_WrappedLogger">WrappedLogger</a></td><td>
The logger to redirect the output.</td></tr></table>&nbsp;
<a href="#hostlogger-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_BeginLogImportant">BeginLogImportant</a></td><td>
All messages within the scope will be passed to the log.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_FlushLoggers">FlushLoggers</a></td><td>
Flushes the loggers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_PreprocessLine">PreprocessLine</a></td><td>
Handles well-known prefixes for the line.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_ShouldWrite">ShouldWrite</a></td><td>
Checks if the line should be written.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_Write">Write</a></td><td>
Write the text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_WriteLine">WriteLine()</a></td><td>
Write empty line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_WriteLine_1">WriteLine(LogKind, String)</a></td><td>
Write the line.</td></tr></table>&nbsp;
<a href="#hostlogger-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Loggers_HostLogger_LogImportantAreaEnd">LogImportantAreaEnd</a></td><td>
The end prefix for important log area. Lines between start and end prefixes will be written even if <a href="T_CodeJam_PerfTests_Loggers_HostLogMode">HostLogMode</a> filter applied.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Loggers_HostLogger_LogImportantAreaStart">LogImportantAreaStart</a></td><td>
The start prefix for important log area. Lines between start and end prefixes will be written even if <a href="T_CodeJam_PerfTests_Loggers_HostLogMode">HostLogMode</a> filter applied.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Loggers_HostLogger_LogImportantInfoPrefix">LogImportantInfoPrefix</a></td><td>
The prefix for important log lines. Lines with this prefix will be written even if <a href="T_CodeJam_PerfTests_Loggers_HostLogMode">HostLogMode</a> filter applied.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Loggers_HostLogger_LogInfoPrefix">LogInfoPrefix</a></td><td>
The prefix for informational log lines. Lines with this prefix will be written even if <a href="T_CodeJam_PerfTests_Loggers_HostLogMode">HostLogMode</a> filter applied.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Loggers_HostLogger_LogVerbosePrefix">LogVerbosePrefix</a></td><td>
The prefix for verbose log lines. Lines with this prefix will be written only if <a href="T_CodeJam_PerfTests_Loggers_HostLogMode">AllMessages</a> mode set.</td></tr></table>&nbsp;
<a href="#hostlogger-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine">WriteSeparatorLine()</a></td><td>Overloaded.  
Helper method that writes separator log line.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine_1">WriteSeparatorLine(String)</a></td><td>Overloaded.  
Helper method that writes separator log line.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BenchmarkDotNet_Helpers_BenchmarkHelpers_WriteSeparatorLine_2">WriteSeparatorLine(String, Boolean)</a></td><td>Overloaded.  
Helper method that writes separator log line.
 (Defined by <a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers</a>.)</td></tr></table>&nbsp;
<a href="#hostlogger-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Loggers">CodeJam.PerfTests.Loggers Namespace</a><br />ILogger<br />