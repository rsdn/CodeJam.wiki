# StringExtensions.TrimSuffix Method (String, String, IEqualityComparer(String))
 _**\[This is preliminary documentation and is subject to change.\]**_

Trims *str* suffix if it equals to *suffix*.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static string TrimSuffix(
	[NotNullAttribute] this string str,
	[CanBeNullAttribute] string suffix,
	[NotNullAttribute] IEqualityComparer<string> comparer
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function TrimSuffix ( 
	<NotNullAttribute> str As String,
	<CanBeNullAttribute> suffix As String,
	<NotNullAttribute> comparer As IEqualityComparer(Of String)
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member TrimSuffix : 
        [<NotNullAttribute>] str : string * 
        [<CanBeNullAttribute>] suffix : string * 
        [<NotNullAttribute>] comparer : IEqualityComparer<string> -> string 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="str"/> documentation for "M:CodeJam.StringExtensions.TrimSuffix(System.String,System.String,System.Collections.Generic.IEqualityComparer{System.String})"\]</dd><dt>suffix</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="suffix"/> documentation for "M:CodeJam.StringExtensions.TrimSuffix(System.String,System.String,System.Collections.Generic.IEqualityComparer{System.String})"\]</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />\[Missing <param name="comparer"/> documentation for "M:CodeJam.StringExtensions.TrimSuffix(System.String,System.String,System.Collections.Generic.IEqualityComparer{System.String})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:CodeJam.StringExtensions.TrimSuffix(System.String,System.String,System.Collections.Generic.IEqualityComparer{System.String})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_StringExtensions_TrimSuffix">TrimSuffix Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />