# DisjointSetsBase(*T*).IndexToSetId Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Finds a set identifier for the element

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public int IndexToSetId(
	int index
)
```

**VB**<br />
``` VB
Public Function IndexToSetId ( 
	index As Integer
) As Integer
```

**F#**<br />
``` F#
member IndexToSetId : 
        index : int -> int 

```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The element index</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The identifier of the containing set

## Remarks
The set identifier is the index of a single element representing the set. The Union operation may lead to a choice of a different representative for a set. In this case IndexToSetId(oldSetId) may be called to get the new set id.

## See Also


#### Reference
<a href="T_CodeJam_Collections_DisjointSetsBase_1">DisjointSetsBase(T) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />