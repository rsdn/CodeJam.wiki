# SuffixTree.Compact Method 
 

Releases internal structures used only for tree building to free some memory

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public void Compact()
```

**VB**<br />
``` VB
Public Sub Compact
```

**F#**<br />
``` F#
member Compact : unit -> unit 

```


## Remarks
Calling this method may result in a worse building algorithm complexity for subsequent <a href="M_CodeJam_Collections_SuffixTreeBase_Add">Add(String)</a> calls. So, it is not recommended to call it unless no more string are going to be added to the tree.

## See Also


#### Reference
<a href="T_CodeJam_Collections_SuffixTree">SuffixTree Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />