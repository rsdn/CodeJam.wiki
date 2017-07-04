# OwnedCollection(*TOwner*, *TKey*, *TItem*) Class
 

Keyed collection type that allows to associate collection items with the owner.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">System.Collections.ObjectModel.Collection</a>(*TItem*)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">System.Collections.ObjectModel.KeyedCollection</a>(*TKey*, *TItem*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_Collections_OwnedCollectionBase_3">CodeJam.Collections.OwnedCollectionBase</a>(*TOwner*, *TKey*, *TItem*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.Collections.OwnedCollection(TOwner, TKey, TItem)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class OwnedCollection<TOwner, TKey, TItem> : OwnedCollectionBase<TOwner, TKey, TItem>
where TOwner : class
where TItem : class

```

**VB**<br />
``` VB
Public Class OwnedCollection(Of TOwner As Class, TKey, TItem As Class)
	Inherits OwnedCollectionBase(Of TOwner, TKey, TItem)
```

**F#**<br />
``` F#
type OwnedCollection<'TOwner, 'TKey, 'TItem when 'TOwner : not struct when 'TItem : not struct> =  
    class
        inherit OwnedCollectionBase<'TOwner, 'TKey, 'TItem>
    end
```


#### Type Parameters
&nbsp;<dl><dt>TOwner</dt><dd>The type of the owner.</dd><dt>TKey</dt><dd>The type of the key.</dd><dt>TItem</dt><dd>The type of the item.</dd></dl>&nbsp;
The OwnedCollection(TOwner, TKey, TItem) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_OwnedCollection_3__ctor">OwnedCollection(TOwner, TKey, TItem)</a></td><td>
Initializes a new instance of the OwnedCollection(TOwner, TKey, TItem) class.</td></tr></table>&nbsp;
<a href="#ownedcollection(*towner*,-*tkey*,-*titem*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132467" target="_blank">Comparer</a></td><td>
Gets the generic equality comparer that is used to determine equality of keys in the collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(*TKey*, *TItem*).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132433" target="_blank">Count</a></td><td>
Gets the number of elements actually contained in the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132468" target="_blank">Dictionary</a></td><td>
Gets the lookup dictionary of the <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection(TKey, TItem)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(*TKey*, *TItem*).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132470" target="_blank">Item(TKey)</a></td><td>
Gets the element with the specified key.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(*TKey*, *TItem*).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132434" target="_blank">Item(Int32)</a></td><td>
Gets or sets the element at the specified index.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132435" target="_blank">Items</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> wrapper around the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_Collections_OwnedCollectionBase_3_Owner">Owner</a></td><td>
Gets owner for the collection.
 (Inherited from <a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem)</a>.)</td></tr></table>&nbsp;
<a href="#ownedcollection(*towner*,-*tkey*,-*titem*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132404" target="_blank">Add</a></td><td>
Adds an object to the end of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132449" target="_blank">ChangeItemKey</a></td><td>
Changes the key associated with the specified element in the lookup dictionary.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(*TKey*, *TItem*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132405" target="_blank">Clear</a></td><td>
Removes all elements from the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_OwnedCollectionBase_3_ClearItems">ClearItems</a></td><td>
Removes all elements from the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>. Clears owner for the items being removed.
 (Inherited from <a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132452" target="_blank">Contains(TKey)</a></td><td>
Determines whether the collection contains an element with the specified key.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(*TKey*, *TItem*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132407" target="_blank">Contains(T)</a></td><td>
Determines whether an element is in the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132408" target="_blank">CopyTo</a></td><td>
Copies the entire <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> to a compatible one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at the specified index of the target array.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132409" target="_blank">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_OwnedCollection_3_GetKey">GetKey</a></td><td>
Gets a key for the item.
 (Overrides <a href="M_CodeJam_Collections_OwnedCollectionBase_3_GetKey">OwnedCollectionBase(TOwner, TKey, TItem).GetKey(TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_OwnedCollectionBase_3_GetKeyForItem">GetKeyForItem</a></td><td>
When implemented in a derived class, extracts the key from the specified element.
 (Inherited from <a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_OwnedCollection_3_GetOwner">GetOwner</a></td><td>
Gets the owner of the item.
 (Overrides <a href="M_CodeJam_Collections_OwnedCollectionBase_3_GetOwner">OwnedCollectionBase(TOwner, TKey, TItem).GetOwner(TItem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132410" target="_blank">IndexOf</a></td><td>
Searches for the specified object and returns the zero-based index of the first occurrence within the entire <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132411" target="_blank">Insert</a></td><td>
Inserts an element into the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> at the specified index.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_OwnedCollectionBase_3_InsertItem">InsertItem</a></td><td>
Inserts an element into the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> at the specified index. Sets owner for the items being added.
 (Inherited from <a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132459" target="_blank">Remove(TKey)</a></td><td>
Removes the element with the specified key from the <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection(TKey, TItem)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(*TKey*, *TItem*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132413" target="_blank">Remove(T)</a></td><td>
Removes the first occurrence of a specific object from the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132414" target="_blank">RemoveAt</a></td><td>
Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(*TItem*).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_OwnedCollectionBase_3_RemoveItem">RemoveItem</a></td><td>
Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>. Clears owner for the item being removed.
 (Inherited from <a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_OwnedCollectionBase_3_SetItem">SetItem</a></td><td>
Replaces the element at the specified index. Sets owner for the items being added. Clears owner for the item being removed.
 (Inherited from <a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_OwnedCollection_3_SetOwner">SetOwner</a></td><td>
Sets the owner of the item.
 (Overrides <a href="M_CodeJam_Collections_OwnedCollectionBase_3_SetOwner">OwnedCollectionBase(TOwner, TKey, TItem).SetOwner(TItem, TOwner)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#ownedcollection(*towner*,-*tkey*,-*titem*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">System.Collections.ObjectModel.Collection(T)</a><br />