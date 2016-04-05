# DebugCode.NotNullNorWhiteSpace Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Ensures that *arg* is not null nor white space

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void NotNullNorWhiteSpace(
	string arg,
	string argName
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub NotNullNorWhiteSpace ( 
	arg As String,
	argName As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member NotNullNorWhiteSpace : 
        arg : string * 
        argName : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>arg</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="arg"/> documentation for "M:CodeJam.DebugCode.NotNullNorWhiteSpace(System.String,System.String)"\]</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="argName"/> documentation for "M:CodeJam.DebugCode.NotNullNorWhiteSpace(System.String,System.String)"\]</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />