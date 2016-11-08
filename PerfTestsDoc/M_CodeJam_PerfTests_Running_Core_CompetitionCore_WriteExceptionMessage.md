# CompetitionCore.WriteExceptionMessage Method 
 

Writes the setup exception message.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static void WriteExceptionMessage(
	this CompetitionState competitionState,
	MessageSource messageSource,
	MessageSeverity messageSeverity,
	string message,
	Exception ex
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub WriteExceptionMessage ( 
	competitionState As CompetitionState,
	messageSource As MessageSource,
	messageSeverity As MessageSeverity,
	message As String,
	ex As Exception
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WriteExceptionMessage : 
        competitionState : CompetitionState * 
        messageSource : MessageSource * 
        messageSeverity : MessageSeverity * 
        message : string * 
        ex : Exception -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>competitionState</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Core_CompetitionState">CodeJam.PerfTests.Running.Core.CompetitionState</a><br />State of the run.</dd><dt>messageSource</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSource">CodeJam.PerfTests.Running.Messages.MessageSource</a><br />Source of the message.</dd><dt>messageSeverity</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSeverity">CodeJam.PerfTests.Running.Messages.MessageSeverity</a><br />Severity of the message.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The explanation for the exception.</dd><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception to write.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_PerfTests_Running_Core_CompetitionState">CompetitionState</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_CompetitionCore">CompetitionCore Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />