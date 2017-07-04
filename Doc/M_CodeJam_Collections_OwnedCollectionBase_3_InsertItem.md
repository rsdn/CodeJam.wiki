# OwnedCollectionBase(*TOwner*, *TKey*, *TItem*).InsertItem Method 
 

Inserts an element into the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> at the specified index. Sets owner for the items being added.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override void InsertItem(
	int index,
	TItem item
)
```

**VB**<br />
``` VB
Protected Overrides Sub InsertItem ( 
	index As Integer,
	item As TItem
)
```

**F#**<br />
``` F#
abstract InsertItem : 
        index : int * 
        item : 'TItem -> unit 
override InsertItem : 
        index : int * 
        item : 'TItem -> unit 
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index at which *item* should be inserted.</dd><dt>item</dt><dd>Type: <a href="T_CodeJam_Collections_OwnedCollectionBase_3">*TItem*</a><br />The object to insert. The value can be null for reference types.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />