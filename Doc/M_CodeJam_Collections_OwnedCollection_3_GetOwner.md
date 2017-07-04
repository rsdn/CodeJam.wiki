# OwnedCollection(*TOwner*, *TKey*, *TItem*).GetOwner Method 
 

Gets the owner of the item.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override TOwner GetOwner(
	TItem item
)
```

**VB**<br />
``` VB
Protected Overrides Function GetOwner ( 
	item As TItem
) As TOwner
```

**F#**<br />
``` F#
abstract GetOwner : 
        item : 'TItem -> 'TOwner 
override GetOwner : 
        item : 'TItem -> 'TOwner 
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_CodeJam_Collections_OwnedCollection_3">*TItem*</a><br />The item.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Collections_OwnedCollection_3">*TOwner*</a><br />Owner of the item.

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollection_3">OwnedCollection(TOwner, TKey, TItem) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />