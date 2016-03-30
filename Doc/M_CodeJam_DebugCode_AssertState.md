# DebugCode.AssertState Method (Boolean, String)
 _**\[This is preliminary documentation and is subject to change.\]**_

State assertion

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
[AssertionMethodAttribute]
public static void AssertState(
	bool condition,
	[NotNullAttribute] string message
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
<AssertionMethodAttribute>
Public Shared Sub AssertState ( 
	condition As Boolean,
	<NotNullAttribute> message As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
[<AssertionMethodAttribute>]
static member AssertState : 
        condition : bool * 
        [<NotNullAttribute>] message : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>condition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="condition"/> documentation for "M:CodeJam.DebugCode.AssertState(System.Boolean,System.String)"\]</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="message"/> documentation for "M:CodeJam.DebugCode.AssertState(System.Boolean,System.String)"\]</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="Overload_CodeJam_DebugCode_AssertState">AssertState Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />