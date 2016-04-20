# StringExtensions.ToHexString Method (Byte[], String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates hex representation of byte array.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string ToHexString(
	this byte[] data,
	string byteSeparator
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToHexString ( 
	data As Byte(),
	byteSeparator As String
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToHexString : 
        data : byte[] * 
        byteSeparator : string -> string 

```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Byte array.</dd><dt>byteSeparator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Separator between bytes. If null - no separator used.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />*data* represented as a series of hexadecimal representations divided by separator.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*data* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_Strings_StringExtensions_ToHexString">ToHexString Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />