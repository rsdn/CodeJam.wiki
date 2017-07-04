# OwnedCollection(*TOwner*, *TKey*, *TItem*).SetOwner Method 
 

Sets the owner of the item.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override void SetOwner(
	TItem item,
	TOwner owner
)
```

**VB**<br />
``` VB
Protected Overrides Sub SetOwner ( 
	item As TItem,
	owner As TOwner
)
```

**F#**<br />
``` F#
abstract SetOwner : 
        item : 'TItem * 
        owner : 'TOwner -> unit 
override SetOwner : 
        item : 'TItem * 
        owner : 'TOwner -> unit 
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_CodeJam_Collections_OwnedCollection_3">*TItem*</a><br />The item.</dd><dt>owner</dt><dd>Type: <a href="T_CodeJam_Collections_OwnedCollection_3">*TOwner*</a><br />The owner of the item.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollection_3">OwnedCollection(TOwner, TKey, TItem) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />