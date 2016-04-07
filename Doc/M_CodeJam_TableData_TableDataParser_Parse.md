# TableDataParser.Parse Method (TableDataParser.Parser, TextReader)
 _**\[This is preliminary documentation and is subject to change.\]**_

Parses table data.

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<DataLine> Parse(
	this TableDataParser.Parser parser,
	TextReader reader
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Parse ( 
	parser As TableDataParser.Parser,
	reader As TextReader
) As IEnumerable(Of DataLine)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Parse : 
        parser : TableDataParser.Parser * 
        reader : TextReader -> IEnumerable<DataLine> 

```


#### Parameters
&nbsp;<dl><dt>parser</dt><dd>Type: <a href="T_CodeJam_TableData_TableDataParser_Parser">CodeJam.TableData.TableDataParser.Parser</a><br />Instance of specific parser.</dd><dt>reader</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">System.IO.TextReader</a><br />Text to parse</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_TableData_DataLine">DataLine</a>)<br />Enumeration of <a href="T_CodeJam_TableData_DataLine">DataLine</a> contained parsed data.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_TableData_TableDataParser_Parser">TableDataParser.Parser</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_TableData_TableDataParser">TableDataParser Class</a><br /><a href="Overload_CodeJam_TableData_TableDataParser_Parse">Parse Overload</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />