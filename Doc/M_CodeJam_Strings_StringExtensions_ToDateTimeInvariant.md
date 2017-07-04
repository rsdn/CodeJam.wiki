# StringExtensions.ToDateTimeInvariant Method 
 

Converts the string representation of a number in a specified style and culture-invariant format to its <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> equivalent. A return value indicates whether the conversion succeeded.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Nullable<DateTime> ToDateTimeInvariant(
	this string str,
	DateTimeStyles dateStyle = DateTimeStyles.None
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToDateTimeInvariant ( 
	str As String,
	Optional dateStyle As DateTimeStyles = DateTimeStyles.None
) As Nullable(Of DateTime)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToDateTimeInvariant : 
        str : string * 
        ?dateStyle : DateTimeStyles 
(* Defaults:
        let _dateStyle = defaultArg dateStyle DateTimeStyles.None
*)
-> Nullable<DateTime> 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing a number to convert. The string is interpreted using the style specified by *dateStyle*.</dd><dt>dateStyle (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/91hfhz89" target="_blank">System.Globalization.DateTimeStyles</a><br />A bitwise combination of enumeration values that indicates the style elements that can be present in *str*. Default value is Integer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />When this method returns, contains the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value equivalent of the number contained in *str*, if the conversion succeeded, or null if the conversion failed. The conversion fails if the *str* parameter is null or String.Empty, is not in a format compliant withstyle, or represents a number less than <a href="http://msdn2.microsoft.com/en-us/library/9zf72w1a" target="_blank">MinValue</a> or greater than <a href="http://msdn2.microsoft.com/en-us/library/099wkxae" target="_blank">MaxValue</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />