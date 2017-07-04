# DateTimeRangeExtensions.MakeExclusive Method (Range(DateTime))
 

Replaces inclusive boundaries with exclusive ones.

**Namespace:**&nbsp;<a href="N_CodeJam_Dates">CodeJam.Dates</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<DateTime> MakeExclusive(
	this Range<DateTime> range
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function MakeExclusive ( 
	range As Range(Of DateTime)
) As Range(Of DateTime)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member MakeExclusive : 
        range : Range<DateTime> -> Range<DateTime> 

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />The date range.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />A range with inclusive boundaries.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_1">Range</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Dates_DateTimeRangeExtensions">DateTimeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Dates_DateTimeRangeExtensions_MakeExclusive">MakeExclusive Overload</a><br /><a href="N_CodeJam_Dates">CodeJam.Dates Namespace</a><br />