# OwnedCollectionBase(*TOwner*, *TKey*, *TItem*).GetKey Method 
 

Gets a key for the item.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected abstract TKey GetKey(
	TItem item
)
```

**VB**<br />
``` VB
Protected MustOverride Function GetKey ( 
	item As TItem
) As TKey
```

**F#**<br />
``` F#
abstract GetKey : 
        item : 'TItem -> 'TKey 

```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_CodeJam_Collections_OwnedCollectionBase_3">*TItem*</a><br />The item.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Collections_OwnedCollectionBase_3">*TKey*</a><br />Key for the item.

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />