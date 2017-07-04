# OwnedCollection(*TOwner*, *TKey*, *TItem*) Constructor 
 

Initializes a new instance of the <a href="T_CodeJam_Collections_OwnedCollection_3">OwnedCollection(TOwner, TKey, TItem)</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public OwnedCollection(
	TOwner owner,
	Func<TItem, TOwner> ownerGetter,
	Action<TItem, TOwner> ownerSetter,
	Func<TItem, TKey> keyGetter
)
```

**VB**<br />
``` VB
Public Sub New ( 
	owner As TOwner,
	ownerGetter As Func(Of TItem, TOwner),
	ownerSetter As Action(Of TItem, TOwner),
	keyGetter As Func(Of TItem, TKey)
)
```

**F#**<br />
``` F#
new : 
        owner : 'TOwner * 
        ownerGetter : Func<'TItem, 'TOwner> * 
        ownerSetter : Action<'TItem, 'TOwner> * 
        keyGetter : Func<'TItem, 'TKey> -> OwnedCollection
```


#### Parameters
&nbsp;<dl><dt>owner</dt><dd>Type: <a href="T_CodeJam_Collections_OwnedCollection_3">*TOwner*</a><br />The owner for the collection.</dd><dt>ownerGetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Collections_OwnedCollection_3">*TItem*</a>, <a href="T_CodeJam_Collections_OwnedCollection_3">*TOwner*</a>)<br />Owner getter for the item.</dd><dt>ownerSetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">System.Action</a>(<a href="T_CodeJam_Collections_OwnedCollection_3">*TItem*</a>, <a href="T_CodeJam_Collections_OwnedCollection_3">*TOwner*</a>)<br />Owner setter for the item.</dd><dt>keyGetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Collections_OwnedCollection_3">*TItem*</a>, <a href="T_CodeJam_Collections_OwnedCollection_3">*TKey*</a>)<br />Key getter for the item.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollection_3">OwnedCollection(TOwner, TKey, TItem) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />