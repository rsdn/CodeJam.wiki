# TableDataParser.Parser Delegate
 _**\[This is preliminary documentation and is subject to change.\]**_

Reads single line from table data and parses it.

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public delegate string[] Parser(
	TextReader reader,
	ref int lineNum
)
```

**VB**<br />
``` VB
Public Delegate Function Parser ( 
	reader As TextReader,
	ByRef lineNum As Integer
) As String()
```

**F#**<br />
``` F#
type Parser = 
    delegate of 
        reader : TextReader * 
        lineNum : int byref -> string[]
```


#### Parameters
&nbsp;<dl><dt>reader</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">System.IO.TextReader</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a> to read data from</dd><dt>lineNum</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />current number of line</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />Null, if end of file reached, string[0] if line contains no valued, or array of values.

## See Also


#### Reference
<a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />