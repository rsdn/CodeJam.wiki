# DebugCode.BugIf Method (Boolean, String)
 

Asserts if the given condition is satisfied.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void BugIf(
	bool condition,
	string message
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub BugIf ( 
	condition As Boolean,
	message As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member BugIf : 
        condition : bool * 
        message : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>condition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />The condition to check.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="Overload_CodeJam_DebugCode_BugIf">BugIf Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />