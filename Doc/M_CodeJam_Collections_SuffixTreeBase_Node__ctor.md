# SuffixTreeBase.Node Constructor 
 

Constructs a new node

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public Node(
	int begin,
	int end,
	bool terminal,
	List<int> children = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	begin As Integer,
	end As Integer,
	terminal As Boolean,
	Optional children As List(Of Integer) = Nothing
)
```

**F#**<br />
``` F#
new : 
        begin : int * 
        end : int * 
        terminal : bool * 
        ?children : List<int> 
(* Defaults:
        let _children = defaultArg children null
*)
-> Node
```


#### Parameters
&nbsp;<dl><dt>begin</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An edge start offset</dd><dt>end</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An edge end offset</dd><dt>terminal</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Is the edge terminates the string or not</dd><dt>children (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />A list of child nodes (edges)</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Collections_SuffixTreeBase_Node">SuffixTreeBase.Node Structure</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />