# StringExtensions.ToBytes Method (String, Encoding)
 _**\[This is preliminary documentation and is subject to change.\]**_

Encodes all the characters in the specified string into a sequence of bytes.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static byte[] ToBytes(
	this string str,
	Encoding encoding
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToBytes ( 
	str As String,
	encoding As Encoding
) As Byte()
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToBytes : 
        str : string * 
        encoding : Encoding -> byte[] 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string containing the characters to encode.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />Encoding to convert.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />A byte array containing the results of encoding the specified set of characters.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_Strings_StringExtensions_ToBytes">ToBytes Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />