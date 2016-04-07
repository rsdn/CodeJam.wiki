# ITableDataFormatter.FormatLine Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Prints line of table data.

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
string FormatLine(
	string[] values,
	int[] columnWidths
)
```

**VB**<br />
``` VB
Function FormatLine ( 
	values As String(),
	columnWidths As Integer()
) As String
```

**F#**<br />
``` F#
abstract FormatLine : 
        values : string[] * 
        columnWidths : int[] -> string 

```


#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Line values.</dd><dt>columnWidths</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Array of column widths.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />String representatiopn of values

## See Also


#### Reference
<a href="T_CodeJam_TableData_ITableDataFormatter">ITableDataFormatter Interface</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />