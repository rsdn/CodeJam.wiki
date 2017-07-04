# RangeIntersection(*T*, *TKey*).ToString Method (String, IFormatProvider)
 

Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public string ToString(
	string format,
	IFormatProvider formatProvider
)
```

**VB**<br />
``` VB
Public Function ToString ( 
	format As String,
	formatProvider As IFormatProvider
) As String
```

**F#**<br />
``` F#
abstract ToString : 
        format : string * 
        formatProvider : IFormatProvider -> string 
override ToString : 
        format : string * 
        formatProvider : IFormatProvider -> string 
```


#### Parameters
&nbsp;<dl><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The format string.</dd><dt>formatProvider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />The format provider.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of the range.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bhf180ey" target="_blank">IFormattable.ToString(String, IFormatProvider)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeIntersection_2">RangeIntersection(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_RangeIntersection_2_ToString">ToString Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">System.IFormattable</a><br />