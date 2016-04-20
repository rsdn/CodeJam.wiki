# StringExtensions.SplitWithTrim Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Splits *source* and returns whitespace trimmed parts.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<string> SplitWithTrim(
	this string source,
	params char[] separators
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function SplitWithTrim ( 
	source As String,
	ParamArray separators As Char()
) As IEnumerable(Of String)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member SplitWithTrim : 
        source : string * 
        separators : char[] -> IEnumerable<string> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Source string.</dd><dt>separators</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a>[]<br />Separator chars</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Enumeration of parts.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />