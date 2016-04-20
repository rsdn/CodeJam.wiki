# StringExtensions.FormatWith Method (String, Object[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Replaces the format items in a specified string with the string representations of corresponding objects in a specified array.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string FormatWith(
	this string format,
	params Object[] args
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FormatWith ( 
	format As String,
	ParamArray args As Object()
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member FormatWith : 
        format : string * 
        args : Object[] -> string 

```


#### Parameters
&nbsp;<dl><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A composite format string.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />An object array that contains zero or more objects to format.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A copy of format in which the format items have been replaced by the string representation of the corresponding objects in args

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_Strings_StringExtensions_FormatWith">FormatWith Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />