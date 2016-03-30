# DebugCode.AssertArgument Method (Boolean, String, String, Object[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for the argument value

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
[AssertionMethodAttribute]
[StringFormatMethodAttribute("messageFormat")]
public static void AssertArgument(
	bool condition,
	[NotNullAttribute][InvokerParameterNameAttribute] string argName,
	[NotNullAttribute] string messageFormat,
	[CanBeNullAttribute] params Object[] args
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
<AssertionMethodAttribute>
<StringFormatMethodAttribute("messageFormat")>
Public Shared Sub AssertArgument ( 
	condition As Boolean,
	<NotNullAttribute><InvokerParameterNameAttribute> argName As String,
	<NotNullAttribute> messageFormat As String,
	<CanBeNullAttribute> ParamArray args As Object()
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
[<AssertionMethodAttribute>]
[<StringFormatMethodAttribute("messageFormat")>]
static member AssertArgument : 
        condition : bool * 
        [<NotNullAttribute>][<InvokerParameterNameAttribute>] argName : string * 
        [<NotNullAttribute>] messageFormat : string * 
        [<CanBeNullAttribute>] args : Object[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>condition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="condition"/> documentation for "M:CodeJam.DebugCode.AssertArgument(System.Boolean,System.String,System.String,System.Object[])"\]</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="argName"/> documentation for "M:CodeJam.DebugCode.AssertArgument(System.Boolean,System.String,System.String,System.Object[])"\]</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="messageFormat"/> documentation for "M:CodeJam.DebugCode.AssertArgument(System.Boolean,System.String,System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />\[Missing <param name="args"/> documentation for "M:CodeJam.DebugCode.AssertArgument(System.Boolean,System.String,System.String,System.Object[])"\]</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="Overload_CodeJam_DebugCode_AssertArgument">AssertArgument Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />