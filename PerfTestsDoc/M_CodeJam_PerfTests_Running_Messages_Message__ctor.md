# Message Constructor 
 

Initializes a new instance of the <a href="T_CodeJam_PerfTests_Running_Messages_Message">Message</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Messages">CodeJam.PerfTests.Running.Messages</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public Message(
	int runNumber,
	int runMessageNumber,
	TimeSpan elapsed,
	MessageSource messageSource,
	MessageSeverity messageSeverity,
	string messageText
)
```

**VB**<br />
``` VB
Public Sub New ( 
	runNumber As Integer,
	runMessageNumber As Integer,
	elapsed As TimeSpan,
	messageSource As MessageSource,
	messageSeverity As MessageSeverity,
	messageText As String
)
```

**F#**<br />
``` F#
new : 
        runNumber : int * 
        runMessageNumber : int * 
        elapsed : TimeSpan * 
        messageSource : MessageSource * 
        messageSeverity : MessageSeverity * 
        messageText : string -> Message
```

<br />

#### Parameters
&nbsp;<dl><dt>runNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of the run the message belongs to.</dd><dt>runMessageNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of the message in the run.</dd><dt>elapsed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />Time elapsed from the start of the benchmark.</dd><dt>messageSource</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSource">CodeJam.PerfTests.Running.Messages.MessageSource</a><br />Source of the message.</dd><dt>messageSeverity</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSeverity">CodeJam.PerfTests.Running.Messages.MessageSeverity</a><br />Severity of the message.</dd><dt>messageText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />>Text of the message.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Messages_Message">Message Class</a><br /><a href="N_CodeJam_PerfTests_Running_Messages">CodeJam.PerfTests.Running.Messages Namespace</a><br />