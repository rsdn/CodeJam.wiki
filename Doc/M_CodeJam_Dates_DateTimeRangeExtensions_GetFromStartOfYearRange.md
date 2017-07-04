# DateTimeRangeExtensions.GetFromStartOfYearRange Method (DateTime)
 

Gets date range from start of the year to the current date.

**Namespace:**&nbsp;<a href="N_CodeJam_Dates">CodeJam.Dates</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<DateTime> GetFromStartOfYearRange(
	this DateTime date
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetFromStartOfYearRange ( 
	date As DateTime
) As Range(Of DateTime)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetFromStartOfYearRange : 
        date : DateTime -> Range<DateTime> 

```


#### Parameters
&nbsp;<dl><dt>date</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The date.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />Date range.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Dates_DateTimeRangeExtensions">DateTimeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Dates_DateTimeRangeExtensions_GetFromStartOfYearRange">GetFromStartOfYearRange Overload</a><br /><a href="N_CodeJam_Dates">CodeJam.Dates Namespace</a><br />