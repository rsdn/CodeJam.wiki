# SuffixTreeBase.AppendNodeText Method 
 

Prints a single node information

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected virtual void AppendNodeText(
	StringBuilder sb,
	int nodeIndex
)
```

**VB**<br />
``` VB
Protected Overridable Sub AppendNodeText ( 
	sb As StringBuilder,
	nodeIndex As Integer
)
```

**F#**<br />
``` F#
abstract AppendNodeText : 
        sb : StringBuilder * 
        nodeIndex : int -> unit 
override AppendNodeText : 
        sb : StringBuilder * 
        nodeIndex : int -> unit 
```


#### Parameters
&nbsp;<dl><dt>sb</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">System.Text.StringBuilder</a><br />The builder to print to</dd><dt>nodeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The node index</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />