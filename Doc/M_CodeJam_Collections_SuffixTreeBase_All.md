# SuffixTreeBase.All Method 
 

Enumerates all suffixes in the suffix tree

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<Suffix> All()
```

**VB**<br />
``` VB
Public Function All As IEnumerable(Of Suffix)
```

**F#**<br />
``` F#
member All : unit -> IEnumerable<Suffix> 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_Collections_Suffix">Suffix</a>)<br />The enumeration of all suffixes in lexicographical order

## Remarks
May return suffixes with the same value of the they are present in different source strings

## See Also


#### Reference
<a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />