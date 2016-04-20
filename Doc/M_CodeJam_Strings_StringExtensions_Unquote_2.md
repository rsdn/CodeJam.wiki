# StringExtensions.Unquote Method (String, Char, Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Remove one set of leading and trailing d*quotationChar*, if both are present.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string Unquote(
	this string arg,
	char quotationChar,
	out bool quoted
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Unquote ( 
	arg As String,
	quotationChar As Char,
	<OutAttribute> ByRef quoted As Boolean
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Unquote : 
        arg : string * 
        quotationChar : char * 
        quoted : bool byref -> string 

```


#### Parameters
&nbsp;<dl><dt>arg</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="arg"/> documentation for "M:CodeJam.Strings.StringExtensions.Unquote(System.String,System.Char,System.Boolean@)"\]</dd><dt>quotationChar</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />\[Missing <param name="quotationChar"/> documentation for "M:CodeJam.Strings.StringExtensions.Unquote(System.String,System.Char,System.Boolean@)"\]</dd><dt>quoted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="quoted"/> documentation for "M:CodeJam.Strings.StringExtensions.Unquote(System.String,System.Char,System.Boolean@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:CodeJam.Strings.StringExtensions.Unquote(System.String,System.Char,System.Boolean@)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_Strings_StringExtensions_Unquote">Unquote Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />