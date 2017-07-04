# OwnedCollectionBase(*TOwner*, *TKey*, *TItem*).GetKeyForItem Method 
 

When implemented in a derived class, extracts the key from the specified element.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override sealed TKey GetKeyForItem(
	TItem item
)
```

**VB**<br />
``` VB
Protected Overrides NotOverridable Function GetKeyForItem ( 
	item As TItem
) As TKey
```

**F#**<br />
``` F#
abstract GetKeyForItem : 
        item : 'TItem -> 'TKey 
override GetKeyForItem : 
        item : 'TItem -> 'TKey 
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_CodeJam_Collections_OwnedCollectionBase_3">*TItem*</a><br />The element from which to extract the key.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Collections_OwnedCollectionBase_3">*TKey*</a><br />The key for the specified element.

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />