# DebugCode.ValidIndexPair Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for from-to index pair

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void ValidIndexPair(
	int fromIndex,
	string fromIndexName,
	int toIndex,
	string toIndexName,
	int length
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub ValidIndexPair ( 
	fromIndex As Integer,
	fromIndexName As String,
	toIndex As Integer,
	toIndexName As String,
	length As Integer
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member ValidIndexPair : 
        fromIndex : int * 
        fromIndexName : string * 
        toIndex : int * 
        toIndexName : string * 
        length : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>fromIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />From index.</dd><dt>fromIndexName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of from index.</dd><dt>toIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />To index.</dd><dt>toIndexName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of to index.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />