# DebugCode.AssertArgument Method (Boolean, String, String, Object[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for the argument value

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void AssertArgument(
	bool condition,
	string argName,
	string messageFormat,
	params Object[] args
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub AssertArgument ( 
	condition As Boolean,
	argName As String,
	messageFormat As String,
	ParamArray args As Object()
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member AssertArgument : 
        condition : bool * 
        argName : string * 
        messageFormat : string * 
        args : Object[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>condition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />The condition to check</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message format.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The arguments.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="Overload_CodeJam_DebugCode_AssertArgument">AssertArgument Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />