# OwnedCollectionBase(*TOwner*, *TKey*, *TItem*).SetItem Method 
 

Replaces the element at the specified index. Sets owner for the items being added. Clears owner for the item being removed.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override void SetItem(
	int index,
	TItem item
)
```

**VB**<br />
``` VB
Protected Overrides Sub SetItem ( 
	index As Integer,
	item As TItem
)
```

**F#**<br />
``` F#
abstract SetItem : 
        index : int * 
        item : 'TItem -> unit 
override SetItem : 
        index : int * 
        item : 'TItem -> unit 
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index of the element to replace.</dd><dt>item</dt><dd>Type: <a href="T_CodeJam_Collections_OwnedCollectionBase_3">*TItem*</a><br />The new value for the element at the specified index. The value can be null for reference types.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />