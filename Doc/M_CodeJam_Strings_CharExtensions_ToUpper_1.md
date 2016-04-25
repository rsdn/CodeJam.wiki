# CharExtensions.ToUpper Method (Char, CultureInfo)
 _**\[This is preliminary documentation and is subject to change.\]**_

Converts the value of a Unicode character to its uppercase equivalent.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static char ToUpper(
	this char chr,
	CultureInfo culture
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToUpper ( 
	chr As Char,
	culture As CultureInfo
) As Char
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToUpper : 
        chr : char * 
        culture : CultureInfo -> char 

```


#### Parameters
&nbsp;<dl><dt>chr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />The Unicode character to convert.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br />An object that supplies culture-specific casing rules.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a><br />The uppercase equivalent of *chr*, modified according to *culture*, or the unchanged value of *chr*, if *chr* is already uppercase or not alphabetic.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_CharExtensions">CharExtensions Class</a><br /><a href="Overload_CodeJam_Strings_CharExtensions_ToUpper">ToUpper Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />