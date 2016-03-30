# DebugCode.NotNullNorEmpty Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Ensures that *arg* is not null nor empty

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
[AssertionMethodAttribute]
public static void NotNullNorEmpty(
	[CanBeNullAttribute] string arg,
	[NotNullAttribute][InvokerParameterNameAttribute] string argName
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
<AssertionMethodAttribute>
Public Shared Sub NotNullNorEmpty ( 
	<CanBeNullAttribute> arg As String,
	<NotNullAttribute><InvokerParameterNameAttribute> argName As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
[<AssertionMethodAttribute>]
static member NotNullNorEmpty : 
        [<CanBeNullAttribute>] arg : string * 
        [<NotNullAttribute>][<InvokerParameterNameAttribute>] argName : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>arg</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="arg"/> documentation for "M:CodeJam.DebugCode.NotNullNorEmpty(System.String,System.String)"\]</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="argName"/> documentation for "M:CodeJam.DebugCode.NotNullNorEmpty(System.String,System.String)"\]</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />