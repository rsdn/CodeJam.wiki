# CsvFormat.CreateParser Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates RFC4180 compliant CSV parser.

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TableDataParser.Parser CreateParser(
	bool allowEscaping = true,
	char columnSeparator = ','
)
```

**VB**<br />
``` VB
Public Shared Function CreateParser ( 
	Optional allowEscaping As Boolean = true,
	Optional columnSeparator As Char = ","C
) As TableDataParser.Parser
```

**F#**<br />
``` F#
static member CreateParser : 
        ?allowEscaping : bool * 
        ?columnSeparator : char 
(* Defaults:
        let _allowEscaping = defaultArg allowEscaping true
        let _columnSeparator = defaultArg columnSeparator ','
*)
-> TableDataParser.Parser 

```


#### Parameters
&nbsp;<dl><dt>allowEscaping (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, allows values escaping.</dd><dt>columnSeparator (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Char to use as column separator</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_TableData_TableDataParser_Parser">TableDataParser.Parser</a><br />Parser to use with <a href="M_CodeJam_TableData_TableDataParser_Parse_1">Parse(TableDataParser.Parser, String)</a>

## See Also


#### Reference
<a href="T_CodeJam_TableData_CsvFormat">CsvFormat Class</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />