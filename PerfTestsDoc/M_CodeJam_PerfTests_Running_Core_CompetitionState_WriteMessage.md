# CompetitionState.WriteMessage Method (MessageSource, MessageSeverity, String)
 

Adds a message for the competition.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public void WriteMessage(
	MessageSource messageSource,
	MessageSeverity messageSeverity,
	string messageText
)
```

**VB**<br />
``` VB
Public Sub WriteMessage ( 
	messageSource As MessageSource,
	messageSeverity As MessageSeverity,
	messageText As String
)
```

**F#**<br />
``` F#
member WriteMessage : 
        messageSource : MessageSource * 
        messageSeverity : MessageSeverity * 
        messageText : string -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>messageSource</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSource">CodeJam.PerfTests.Running.Messages.MessageSource</a><br />Source of the message.</dd><dt>messageSeverity</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSeverity">CodeJam.PerfTests.Running.Messages.MessageSeverity</a><br />Severity of the message.</dd><dt>messageText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text of the message.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_CompetitionState">CompetitionState Class</a><br /><a href="Overload_CodeJam_PerfTests_Running_Core_CompetitionState_WriteMessage">WriteMessage Overload</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />