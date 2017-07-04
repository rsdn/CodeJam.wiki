# DebugUriCode.IsWellFormedRelativeUri Method 
 

Asserts that specified URI is well-formed relative URI.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void IsWellFormedRelativeUri(
	string uri,
	string argName
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub IsWellFormedRelativeUri ( 
	uri As String,
	argName As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member IsWellFormedRelativeUri : 
        uri : string * 
        argName : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The URI.</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugUriCode">DebugUriCode Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />