# StringExtensions.IsPunctuation Method (String, Int32)
 _**\[This is preliminary documentation and is subject to change.\]**_

Indicates whether the character at the specified position in a specified string is categorized as a punctuation.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsPunctuation(
	this string str,
	int index
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsPunctuation ( 
	str As String,
	index As Integer
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member IsPunctuation : 
        str : string * 
        index : int -> bool 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The position of the character to evaluate in *str*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the character at position *index* in *str* is a punctuation character; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_Strings_StringExtensions_IsPunctuation">IsPunctuation Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />