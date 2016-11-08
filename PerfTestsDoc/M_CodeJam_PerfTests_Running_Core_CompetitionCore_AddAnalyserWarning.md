# CompetitionCore.AddAnalyserWarning Method 
 

Reports analyser warning.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static void AddAnalyserWarning(
	this CompetitionState competitionState,
	List<IWarning> warnings,
	MessageSeverity severity,
	string message,
	BenchmarkReport report = null
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub AddAnalyserWarning ( 
	competitionState As CompetitionState,
	warnings As List(Of IWarning),
	severity As MessageSeverity,
	message As String,
	Optional report As BenchmarkReport = Nothing
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member AddAnalyserWarning : 
        competitionState : CompetitionState * 
        warnings : List<IWarning> * 
        severity : MessageSeverity * 
        message : string * 
        ?report : BenchmarkReport 
(* Defaults:
        let _report = defaultArg report null
*)
-> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>competitionState</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Core_CompetitionState">CodeJam.PerfTests.Running.Core.CompetitionState</a><br />State of the run.</dd><dt>warnings</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(IWarning)<br />The list the warnings will be added to.</dd><dt>severity</dt><dd>Type: <a href="T_CodeJam_PerfTests_Running_Messages_MessageSeverity">CodeJam.PerfTests.Running.Messages.MessageSeverity</a><br />Severity of the message.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message.</dd><dt>report (Optional)</dt><dd>Type: BenchmarkReport<br />The report the message belongs to.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_PerfTests_Running_Core_CompetitionState">CompetitionState</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_CompetitionCore">CompetitionCore Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />