# OwnedCollection.Create(*TOwner*, *TItem*) Method (*TOwner*, Func(*TItem*, *TOwner*), Action(*TItem*, *TOwner*))
 

Creates a new instance of the <a href="T_CodeJam_Collections_OwnedCollection_2">OwnedCollection(TOwner, TItem)</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static OwnedCollection<TOwner, TItem> Create<TOwner, TItem>(
	TOwner owner,
	Func<TItem, TOwner> ownerGetter,
	Action<TItem, TOwner> ownerSetter
)
where TOwner : class
where TItem : class

```

**VB**<br />
``` VB
Public Shared Function Create(Of TOwner As Class, TItem As Class) ( 
	owner As TOwner,
	ownerGetter As Func(Of TItem, TOwner),
	ownerSetter As Action(Of TItem, TOwner)
) As OwnedCollection(Of TOwner, TItem)
```

**F#**<br />
``` F#
static member Create : 
        owner : 'TOwner * 
        ownerGetter : Func<'TItem, 'TOwner> * 
        ownerSetter : Action<'TItem, 'TOwner> -> OwnedCollection<'TOwner, 'TItem>  when 'TOwner : not struct when 'TItem : not struct

```


#### Parameters
&nbsp;<dl><dt>owner</dt><dd>Type: *TOwner*<br />The owner for the collection.</dd><dt>ownerGetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TItem*, *TOwner*)<br />Owner getter for the item.</dd><dt>ownerSetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">System.Action</a>(*TItem*, *TOwner*)<br />Owner setter for the item.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TOwner</dt><dd>The type of the owner.</dd><dt>TItem</dt><dd>The type of the item.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Collections_OwnedCollection_2">OwnedCollection</a>(*TOwner*, *TItem*)<br />A new instance of the <a href="T_CodeJam_Collections_OwnedCollection_2">OwnedCollection(TOwner, TItem)</a> class.

## See Also


#### Reference
<a href="T_CodeJam_Collections_OwnedCollection">OwnedCollection Class</a><br /><a href="Overload_CodeJam_Collections_OwnedCollection_Create">Create Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />