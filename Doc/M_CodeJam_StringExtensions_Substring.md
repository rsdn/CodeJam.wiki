# StringExtensions.Substring Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Retrieves a substring from *str*.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static string Substring(
	[NotNullAttribute] this string str,
	StringOrigin origin,
	int length
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function Substring ( 
	<NotNullAttribute> str As String,
	origin As StringOrigin,
	length As Integer
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member Substring : 
        [<NotNullAttribute>] str : string * 
        origin : StringOrigin * 
        length : int -> string 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /></dd><dt>origin</dt><dd>Type: <a href="T_CodeJam_StringOrigin">CodeJam.StringOrigin</a><br />Specifies the beginning, or the end as a reference point for offset, using a value of type <a href="T_CodeJam_StringOrigin">StringOrigin</a>.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of characters in the substring.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string that is equivalent to the substring of length *length* that begins at *origin* in *str*, or Empty if length of *str* or *length* is zero.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_StringExtensions">StringExtensions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />