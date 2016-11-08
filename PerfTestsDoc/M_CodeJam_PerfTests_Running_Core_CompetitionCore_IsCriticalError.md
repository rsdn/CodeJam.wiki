# CompetitionCore.IsCriticalError Method 
 

The message severity is setup error or higher.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsCriticalError(
	this MessageSeverity severity
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsCriticalError ( 
	severity As MessageSeverity
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member IsCriticalError : 
        severity : MessageSeverity -> bool 

```

<br />

#### Parameters
&nbsp;<dl><dt>severity</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSeverity">CodeJam.PerfTests.Running.Messages.MessageSeverity</a><br />The severity to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the severity is setup error or higher.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_PerfTests_Running_Messages_MessageSeverity">MessageSeverity</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_CompetitionCore">CompetitionCore Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />