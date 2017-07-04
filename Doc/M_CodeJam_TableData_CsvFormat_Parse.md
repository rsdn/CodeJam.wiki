# CsvFormat.Parse Method 
 

Parses CSV data.

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<DataLine> Parse(
	TextReader reader,
	bool allowEscaping = true,
	char columnSeparator = ','
)
```

**VB**<br />
``` VB
Public Shared Function Parse ( 
	reader As TextReader,
	Optional allowEscaping As Boolean = true,
	Optional columnSeparator As Char = ","C
) As IEnumerable(Of DataLine)
```

**F#**<br />
``` F#
static member Parse : 
        reader : TextReader * 
        ?allowEscaping : bool * 
        ?columnSeparator : char 
(* Defaults:
        let _allowEscaping = defaultArg allowEscaping true
        let _columnSeparator = defaultArg columnSeparator ','
*)
-> IEnumerable<DataLine> 

```


#### Parameters
&nbsp;<dl><dt>reader</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">System.IO.TextReader</a><br />Text to parse</dd><dt>allowEscaping (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, allows values escaping.</dd><dt>columnSeparator (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Char to use as column separator</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_TableData_DataLine">DataLine</a>)<br />Enumeration of <a href="T_CodeJam_TableData_DataLine">DataLine</a> contained parsed data.

## See Also


#### Reference
<a href="T_CodeJam_TableData_CsvFormat">CsvFormat Class</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />