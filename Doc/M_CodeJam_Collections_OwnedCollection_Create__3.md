# OwnedCollection.Create(*TOwner*, *TKey*, *TItem*) Method (*TOwner*, Func(*TItem*, *TOwner*), Action(*TItem*, *TOwner*), Func(*TItem*, *TKey*))
 

Creates a new instance of the <a href="T_CodeJam_Collections_OwnedCollection_3">OwnedCollection(TOwner, TKey, TItem)</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static OwnedCollection<TOwner, TKey, TItem> Create<TOwner, TKey, TItem>(
	TOwner owner,
	Func<TItem, TOwner> ownerGetter,
	Action<TItem, TOwner> ownerSetter,
	Func<TItem, TKey> keyGetter
)
where TOwner : class
where TItem : class

```

**VB**<br />
``` VB
Public Shared Function Create(Of TOwner As Class, TKey, TItem As Class) ( 
	owner As TOwner,
	ownerGetter As Func(Of TItem, TOwner),
	ownerSetter As Action(Of TItem, TOwner),
	keyGetter As Func(Of TItem, TKey)
) As OwnedCollection(Of TOwner, TKey, TItem)
```

**F#**<br />
``` F#
static member Create : 
        owner : 'TOwner * 
        ownerGetter : Func<'TItem, 'TOwner> * 
        ownerSetter : Action<'TItem, 'TOwner> * 
        keyGetter : Func<'TItem, 'TKey> -> OwnedCollection<'TOwner, 'TKey, 'TItem>  when 'TOwner : not struct when 'TItem : not struct

```


#### Parameters
&nbsp;<dl><dt>owner</dt><dd>Type: *TOwner*<br />The owner for the collection.</dd><dt>ownerGetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TItem*, *TOwner*)<br />Owner getter for the item.</dd><dt>ownerSetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">System.Action</a>(*TItem*, *TOwner*)<br />Owner setter for the item.</dd><dt>keyGetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TItem*, *TKey*)<br />Key getter for the item.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TOwner</dt><dd>The type of the owner.</dd><dt>TKey</dt><dd>The type of the key.</dd><dt>TItem</dt><dd>The type of the item.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Collections_OwnedCollection_3">OwnedCollection</a>(*TOwner*, *TKey*, *TItem*)<br />A new instance of the <a href="T_CodeJam_Collections_OwnedCollection_3">OwnedCollection(TOwner, TKey, TItem)</a> class.

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollection">OwnedCollection Class</a><br /><a href="Overload_CodeJam_Collections_OwnedCollection_Create">Create Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />