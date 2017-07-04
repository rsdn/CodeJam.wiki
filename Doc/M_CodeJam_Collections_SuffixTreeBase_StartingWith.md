# SuffixTreeBase.StartingWith Method 
 

Enumerates all suffixes starting with the given prefix

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<Suffix> StartingWith(
	string prefix
)
```

**VB**<br />
``` VB
Public Function StartingWith ( 
	prefix As String
) As IEnumerable(Of Suffix)
```

**F#**<br />
``` F#
member StartingWith : 
        prefix : string -> IEnumerable<Suffix> 

```


#### Parameters
&nbsp;<dl><dt>prefix</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The prefix to find</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_Collections_Suffix">Suffix</a>)<br />The enumeration of all suffixes with the given prefix in lexicographical order

## See Also


#### Reference
<a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />