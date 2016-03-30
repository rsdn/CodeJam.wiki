# StringExtensions.FormatWith Method (String, Object, Object, Object)
 _**\[This is preliminary documentation and is subject to change.\]**_

Replaces the format items in a specified string with the string representation of three specified objects.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
[StringFormatMethodAttribute("format")]
public static string FormatWith(
	[NotNullAttribute] this string format,
	Object arg0,
	Object arg1,
	Object arg2
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
<StringFormatMethodAttribute("format")>
Public Shared Function FormatWith ( 
	<NotNullAttribute> format As String,
	arg0 As Object,
	arg1 As Object,
	arg2 As Object
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
[<StringFormatMethodAttribute("format")>]
static member FormatWith : 
        [<NotNullAttribute>] format : string * 
        arg0 : Object * 
        arg1 : Object * 
        arg2 : Object -> string 

```


#### Parameters
&nbsp;<dl><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A composite format string.</dd><dt>arg0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The first object to format.</dd><dt>arg1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The second object to format.</dd><dt>arg2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The third object to format.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A copy of *format* in which the format items have been replaced by the string representations of *arg0*, *arg1*, and *arg2*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_StringExtensions_FormatWith">FormatWith Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />