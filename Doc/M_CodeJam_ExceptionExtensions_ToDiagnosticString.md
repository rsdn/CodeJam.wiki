# ExceptionExtensions.ToDiagnosticString Method (Exception)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns detailed exception text.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string ToDiagnosticString(
	this Exception exception
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToDiagnosticString ( 
	exception As Exception
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToDiagnosticString : 
        exception : Exception -> string 

```


#### Parameters
&nbsp;<dl><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Exception to process.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Detailed exception text.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_ExceptionExtensions">ExceptionExtensions Class</a><br /><a href="Overload_CodeJam_ExceptionExtensions_ToDiagnosticString">ToDiagnosticString Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />