# DebugCode.ValidIndexAndCount Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for startIndex-count pair

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void ValidIndexAndCount(
	int startIndex,
	string startIndexName,
	int count,
	string countName,
	int length
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub ValidIndexAndCount ( 
	startIndex As Integer,
	startIndexName As String,
	count As Integer,
	countName As String,
	length As Integer
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member ValidIndexAndCount : 
        startIndex : int * 
        startIndexName : string * 
        count : int * 
        countName : string * 
        length : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The start index.</dd><dt>startIndexName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Start name of the index.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The count.</dd><dt>countName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the count.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />