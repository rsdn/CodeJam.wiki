# StringExtensions.TrimPrefix Method (String, String, IEqualityComparer(String))
 _**\[This is preliminary documentation and is subject to change.\]**_

Trims *str* prefix if it equals to *prefix*.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string TrimPrefix(
	this string str,
	string prefix,
	IEqualityComparer<string> comparer
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function TrimPrefix ( 
	str As String,
	prefix As String,
	comparer As IEqualityComparer(Of String)
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member TrimPrefix : 
        str : string * 
        prefix : string * 
        comparer : IEqualityComparer<string> -> string 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="str"/> documentation for "M:CodeJam.Strings.StringExtensions.TrimPrefix(System.String,System.String,System.Collections.Generic.IEqualityComparer{System.String})"\]</dd><dt>prefix</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="prefix"/> documentation for "M:CodeJam.Strings.StringExtensions.TrimPrefix(System.String,System.String,System.Collections.Generic.IEqualityComparer{System.String})"\]</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />\[Missing <param name="comparer"/> documentation for "M:CodeJam.Strings.StringExtensions.TrimPrefix(System.String,System.String,System.Collections.Generic.IEqualityComparer{System.String})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:CodeJam.Strings.StringExtensions.TrimPrefix(System.String,System.String,System.Collections.Generic.IEqualityComparer{System.String})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_Strings_StringExtensions_TrimPrefix">TrimPrefix Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />