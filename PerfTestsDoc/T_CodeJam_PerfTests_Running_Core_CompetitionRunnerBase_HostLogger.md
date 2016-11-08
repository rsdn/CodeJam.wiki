# CompetitionRunnerBase.HostLogger Class
 

Base class for competition runner's host logger.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Loggers_HostLogger">CodeJam.PerfTests.Loggers.HostLogger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.PerfTests.Running.Core.CompetitionRunnerBase.HostLogger<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_ConsoleCompetitionRunner_ConsoleHostLogger">CodeJam.PerfTests.Running.Core.ConsoleCompetitionRunner.ConsoleHostLogger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_MSTestCompetitionRunner_MSTestHostLogger">CodeJam.PerfTests.Running.Core.MSTestCompetitionRunner.MSTestHostLogger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner_NUnitHostLogger">CodeJam.PerfTests.Running.Core.NUnitCompetitionRunner.NUnitHostLogger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Core_XunitCompetitionRunner_XunitHostLogger">CodeJam.PerfTests.Running.Core.XunitCompetitionRunner.XunitHostLogger</a><br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected abstract class HostLogger : HostLogger
```

**VB**<br />
``` VB
Protected MustInherit Class HostLogger
	Inherits HostLogger
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type HostLogger =  
    class
        inherit HostLogger
    end
```

<br />
The CompetitionRunnerBase.HostLogger type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase_HostLogger__ctor">CompetitionRunnerBase.HostLogger</a></td><td>
Initializes a new instance of the CompetitionRunnerBase.HostLogger class.</td></tr></table>&nbsp;
<a href="#competitionrunnerbase.hostlogger-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Loggers_HostLogger_LogMode">LogMode</a></td><td>
Host logging mode.
 (Inherited from <a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_PerfTests_Loggers_HostLogger_WrappedLogger">WrappedLogger</a></td><td>
The logger to redirect the output.
 (Inherited from <a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger</a>.)</td></tr></table>&nbsp;
<a href="#competitionrunnerbase.hostlogger-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_PreprocessLine">PreprocessLine</a></td><td>
Handles well-known prefixes for the line.
 (Inherited from <a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_ShouldWrite">ShouldWrite</a></td><td>
Checks if the line should be written.
 (Inherited from <a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_Write">Write</a></td><td>
Write the text.
 (Inherited from <a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_WriteLine">WriteLine()</a></td><td>
Write empty line.
 (Inherited from <a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Loggers_HostLogger_WriteLine_1">WriteLine(LogKind, String)</a></td><td>
Write the line.
 (Inherited from <a href="T_CodeJam_PerfTests_Loggers_HostLogger">HostLogger</a>.)</td></tr></table>&nbsp;
<a href="#competitionrunnerbase.hostlogger-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br /><a href="T_CodeJam_PerfTests_Loggers_HostLogger">CodeJam.PerfTests.Loggers.HostLogger</a><br />