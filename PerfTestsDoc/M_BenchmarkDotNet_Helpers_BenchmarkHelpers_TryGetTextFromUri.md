# BenchmarkHelpers.TryGetTextFromUri Method (String)
 

Tries to obtain text from the given URI.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static TextReader TryGetTextFromUri(
	string uri
)
```

**VB**<br />
``` VB
Public Shared Function TryGetTextFromUri ( 
	uri As String
) As TextReader
```

**F#**<br />
``` F#
static member TryGetTextFromUri : 
        uri : string -> TextReader 

```


#### Parameters
&nbsp;<dl><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The URI to geth the text from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a><br />The text reader or `null` if none.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="Overload_BenchmarkDotNet_Helpers_BenchmarkHelpers_TryGetTextFromUri">TryGetTextFromUri Overload</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />