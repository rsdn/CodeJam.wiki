# FixedWidthFormat.Parse Method 
 

Parses table data.

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<DataLine> Parse(
	TextReader reader,
	int[] widths
)
```

**VB**<br />
``` VB
Public Shared Function Parse ( 
	reader As TextReader,
	widths As Integer()
) As IEnumerable(Of DataLine)
```

**F#**<br />
``` F#
static member Parse : 
        reader : TextReader * 
        widths : int[] -> IEnumerable<DataLine> 

```


#### Parameters
&nbsp;<dl><dt>reader</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">System.IO.TextReader</a><br />Text to parse</dd><dt>widths</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Array of column widths</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_TableData_DataLine">DataLine</a>)<br />Enumeration of <a href="T_CodeJam_TableData_DataLine">DataLine</a> contained parsed data.

## See Also


#### Reference
<a href="T_CodeJam_TableData_FixedWidthFormat">FixedWidthFormat Class</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />