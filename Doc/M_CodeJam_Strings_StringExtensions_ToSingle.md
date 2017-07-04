# StringExtensions.ToSingle Method 
 

Converts the string representation of a number in a specified style and culture-specific format to its <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> equivalent. A return value indicates whether the conversion succeeded.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Nullable<float> ToSingle(
	this string str,
	NumberStyles numberStyle = NumberStyles.Float,
	IFormatProvider provider = null
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToSingle ( 
	str As String,
	Optional numberStyle As NumberStyles = NumberStyles.Float,
	Optional provider As IFormatProvider = Nothing
) As Nullable(Of Single)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToSingle : 
        str : string * 
        ?numberStyle : NumberStyles * 
        ?provider : IFormatProvider 
(* Defaults:
        let _numberStyle = defaultArg numberStyle NumberStyles.Float
        let _provider = defaultArg provider null
*)
-> Nullable<float32> 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing a number to convert. The string is interpreted using the style specified by *numberStyle*.</dd><dt>numberStyle (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">System.Globalization.NumberStyles</a><br />A bitwise combination of enumeration values that indicates the style elements that can be present in *str*. Default value is Float.</dd><dt>provider (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />An object that supplies culture-specific formatting information about *str*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>)<br />When this method returns, contains the <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> value equivalent of the number contained in *str*, if the conversion succeeded, or null if the conversion failed. The conversion fails if the *str* parameter is null or String.Empty, is not in a format compliant withstyle, or represents a number less than <a href="http://msdn2.microsoft.com/en-us/library/0798cz53" target="_blank">MinValue</a> or greater than <a href="http://msdn2.microsoft.com/en-us/library/fw72k6s0" target="_blank">MaxValue</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />