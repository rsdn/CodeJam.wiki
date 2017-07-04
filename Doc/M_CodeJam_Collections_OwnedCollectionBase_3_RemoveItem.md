# OwnedCollectionBase(*TOwner*, *TKey*, *TItem*).RemoveItem Method 
 

Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>. Clears owner for the item being removed.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override void RemoveItem(
	int index
)
```

**VB**<br />
``` VB
Protected Overrides Sub RemoveItem ( 
	index As Integer
)
```

**F#**<br />
``` F#
abstract RemoveItem : 
        index : int -> unit 
override RemoveItem : 
        index : int -> unit 
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index of the element to remove.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />