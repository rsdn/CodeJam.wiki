# CompetitionState.WriteMessage Method (MessageSource, MessageSeverity, String, Object[])
 

Adds a message for the competition.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public void WriteMessage(
	MessageSource messageSource,
	MessageSeverity messageSeverity,
	string messageFormat,
	params Object[] args
)
```

**VB**<br />
``` VB
Public Sub WriteMessage ( 
	messageSource As MessageSource,
	messageSeverity As MessageSeverity,
	messageFormat As String,
	ParamArray args As Object()
)
```

**F#**<br />
``` F#
member WriteMessage : 
        messageSource : MessageSource * 
        messageSeverity : MessageSeverity * 
        messageFormat : string * 
        args : Object[] -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>messageSource</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSource">CodeJam.PerfTests.Running.Messages.MessageSource</a><br />Source of the message.</dd><dt>messageSeverity</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSeverity">CodeJam.PerfTests.Running.Messages.MessageSeverity</a><br />Severity of the message.</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message string format.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The arguments for message.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_CompetitionState">CompetitionState Class</a><br /><a href="Overload_CodeJam_PerfTests_Running_Core_CompetitionState_WriteMessage">WriteMessage Overload</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />