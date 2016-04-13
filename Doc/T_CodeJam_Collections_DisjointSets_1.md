# DisjointSets(*T*) Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Generic implementation of the Disjoint sets


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_CodeJam_Collections_DisjointSetsBase_1">CodeJam.Collections.DisjointSetsBase</a>(<a href="T_CodeJam_Collections_DisjointSets_1_Node">DisjointSets(T).Node</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.Collections.DisjointSets(T)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class DisjointSets<T> : DisjointSetsBase<DisjointSets(T).Node>

```

**VB**<br />
``` VB
Public NotInheritable Class DisjointSets(Of T)
	Inherits DisjointSetsBase(Of DisjointSets(T).Node)
```

**F#**<br />
``` F#
[<SealedAttribute>]
type DisjointSets<'T> =  
    class
        inherit DisjointSetsBase<DisjointSets(T).Node>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>&nbsp;
The DisjointSets(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_DisjointSets_1__ctor">DisjointSets(T)()</a></td><td>
Creates an empty Disjoint sets</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_DisjointSets_1__ctor_1">DisjointSets(T)(IEnumerable(T))</a></td><td>
Creates a Disjoint sets with the passed values</td></tr></table>&nbsp;
<a href="#disjointsets(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Collections_DisjointSetsBase_1_Count">Count</a></td><td>
The number of nodes
 (Inherited from <a href="T_CodeJam_Collections_DisjointSetsBase_1">DisjointSetsBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Collections_DisjointSets_1_Item">Item</a></td><td>
Gets an element by its index</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Collections_DisjointSetsBase_1_SetsCount">SetsCount</a></td><td>
The number of disjoint sets
 (Inherited from <a href="T_CodeJam_Collections_DisjointSetsBase_1">DisjointSetsBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#disjointsets(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_DisjointSets_1_Add">Add(IEnumerable(T))</a></td><td>
Appends a list of values</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_DisjointSets_1_Add_1">Add(T)</a></td><td>
Appends a single element</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_DisjointSetsBase_1_IndexToSetId">IndexToSetId</a></td><td>
Finds a set identifier for the element
 (Inherited from <a href="T_CodeJam_Collections_DisjointSetsBase_1">DisjointSetsBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_DisjointSetsBase_1_Union">Union</a></td><td>
Combines to distjoint sets into a single set
 (Inherited from <a href="T_CodeJam_Collections_DisjointSetsBase_1">DisjointSetsBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#disjointsets(*t*)-class">Back to Top</a>

## Remarks
See http://en.wikipedia.org/wiki/Disjoint-set_data_structure

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />