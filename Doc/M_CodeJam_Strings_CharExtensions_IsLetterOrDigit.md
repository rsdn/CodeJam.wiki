# CharExtensions.IsLetterOrDigit Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Indicates whether a Unicode character is categorized as a letterordigit.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsLetterOrDigit(
	this char chr
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsLetterOrDigit ( 
	chr As Char
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member IsLetterOrDigit : 
        chr : char -> bool 

```


#### Parameters
&nbsp;<dl><dt>chr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />The Unicode character to evaluate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *chr* is a letterordigit; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_CharExtensions">CharExtensions Class</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />