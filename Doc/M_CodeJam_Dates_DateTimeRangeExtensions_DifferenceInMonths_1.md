# DateTimeRangeExtensions.DifferenceInMonths Method (Range(DateTimeOffset))
 

Returns delta between two dates measured in months.

**Namespace:**&nbsp;<a href="N_CodeJam_Dates">CodeJam.Dates</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static int DifferenceInMonths(
	this Range<DateTimeOffset> range
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function DifferenceInMonths ( 
	range As Range(Of DateTimeOffset)
) As Integer
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member DifferenceInMonths : 
        range : Range<DateTimeOffset> -> int 

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>)<br />The date range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Delta between two dates measured in months.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_1">Range</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Dates_DateTimeRangeExtensions">DateTimeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Dates_DateTimeRangeExtensions_DifferenceInMonths">DifferenceInMonths Overload</a><br /><a href="N_CodeJam_Dates">CodeJam.Dates Namespace</a><br />