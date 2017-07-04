# DateTimeExtensions.WithYearAndMonth Method (DateTime, Int32, Int32, Boolean)
 

Updates the month and the year of the date.

**Namespace:**&nbsp;<a href="N_CodeJam_Dates">CodeJam.Dates</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static DateTime WithYearAndMonth(
	this DateTime date,
	int year,
	int month,
	bool useLastDay
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WithYearAndMonth ( 
	date As DateTime,
	year As Integer,
	month As Integer,
	useLastDay As Boolean
) As DateTime
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WithYearAndMonth : 
        date : DateTime * 
        year : int * 
        month : int * 
        useLastDay : bool -> DateTime 

```


#### Parameters
&nbsp;<dl><dt>date</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The date.</dd><dt>year</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The year.</dd><dt>month</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The month.</dd><dt>useLastDay</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true`, the call preserves last day of the month, 2001/02/28 => 2004/02/29.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a><br />Updated date.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Dates_DateTimeExtensions">DateTimeExtensions Class</a><br /><a href="Overload_CodeJam_Dates_DateTimeExtensions_WithYearAndMonth">WithYearAndMonth Overload</a><br /><a href="N_CodeJam_Dates">CodeJam.Dates Namespace</a><br />