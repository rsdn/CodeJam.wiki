# FixedWidthFormat.CreateParser Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates fixed width format parser.

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TableDataParser.Parser CreateParser(
	int[] widths
)
```

**VB**<br />
``` VB
Public Shared Function CreateParser ( 
	widths As Integer()
) As TableDataParser.Parser
```

**F#**<br />
``` F#
static member CreateParser : 
        widths : int[] -> TableDataParser.Parser 

```


#### Parameters
&nbsp;<dl><dt>widths</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Array of column widths</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_TableData_TableDataParser_Parser">TableDataParser.Parser</a><br />Parser to use with <a href="M_CodeJam_TableData_TableDataParser_Parse_1">Parse(TableDataParser.Parser, String)</a>

## See Also


#### Reference
<a href="T_CodeJam_TableData_FixedWidthFormat">FixedWidthFormat Class</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />