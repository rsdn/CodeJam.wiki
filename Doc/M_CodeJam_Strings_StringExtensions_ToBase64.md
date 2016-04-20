# StringExtensions.ToBase64 Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Converts an array of bytes to its equivalent string representation that is encoded with base-64 digits. A parameter specifies whether to insert line breaks in the return value.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string ToBase64(
	this byte[] data,
	Base64FormattingOptions options = Base64FormattingOptions.None
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToBase64 ( 
	data As Byte(),
	Optional options As Base64FormattingOptions = Base64FormattingOptions.None
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToBase64 : 
        data : byte[] * 
        ?options : Base64FormattingOptions 
(* Defaults:
        let _options = defaultArg options Base64FormattingOptions.None
*)
-> string 

```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />an array of bytes.</dd><dt>options (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kc05kbs4" target="_blank">System.Base64FormattingOptions</a><br /><a href="http://msdn2.microsoft.com/en-us/library/kc05kbs4" target="_blank">InsertLineBreaks</a> to insert a line break every 76 characters, or <a href="http://msdn2.microsoft.com/en-us/library/kc05kbs4" target="_blank">None</a> to not insert line breaks.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation in base 64 of the elements in *data*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />