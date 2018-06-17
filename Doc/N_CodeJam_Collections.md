# CodeJam.Collections Namespace
 

The CodeJam.Collections namespace contains <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a>, array, or other collections related functionality.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_Array_1">Array(T)</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> type extensions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> class extensions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions</a></td><td>
Various collections extensions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_ComparerBuilder_1">ComparerBuilder(T)</a></td><td>
Builds comparer functions and comparers.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_DictionaryExtensions">DictionaryExtensions</a></td><td>
Extensions for <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a></td><td>
Extensions for <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_IntervalTree_2">IntervalTree(T, TKey)</a></td><td>
Interval tree implementation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_KeyEqualityComparer">KeyEqualityComparer</a></td><td>
Provides static methods for creating <a href="T_CodeJam_Collections_KeyEqualityComparer_2">KeyEqualityComparer(T, TKey)</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_KeyEqualityComparer_2">KeyEqualityComparer(T, TKey)</a></td><td>
An implementation of the <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> interface for compare values by comparing their extracted key values.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_LazyDictionary">LazyDictionary</a></td><td>
Provides static methods for <a href="T_CodeJam_Collections_ILazyDictionary_2">ILazyDictionary(TKey, TValue)</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_LazyDictionary_2">LazyDictionary(TKey, TValue)</a></td><td>
Dictionary with lazy values initialization.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_OwnedCollection">OwnedCollection</a></td><td>
Factory methods for the owned collections.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_OwnedCollection_2">OwnedCollection(TOwner, TItem)</a></td><td>
Collection type that allows to associate collection items with the owner.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_OwnedCollection_3">OwnedCollection(TOwner, TKey, TItem)</a></td><td>
Keyed collection type that allows to associate collection items with the owner.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_OwnedCollectionBase_2">OwnedCollectionBase(TOwner, TItem)</a></td><td>
Base collection type that allows to associate collection items with the owner.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_OwnedCollectionBase_3">OwnedCollectionBase(TOwner, TKey, TItem)</a></td><td>
Base keyed collection type that allows to associate collection items with the owner.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_QueryableExtensions">QueryableExtensions</a></td><td>
Extensions for <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable(T)</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_Sequence">Sequence</a></td><td>
Contains methods for sequence creation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_SuffixTree">SuffixTree</a></td><td>
Implementation of the suffix tree with Ukkonen's algorithm 

## Remarks
See http://stackoverflow.com/questions/9452701/ukkonens-suffix-tree-algorithm-in-plain-english/9513423 and http://www.cise.ufl.edu/~sahni/dsaaj/enrich/c16/suffix.htm</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a></td><td>
Base class for suffix tree algorithm implementation.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Collections_IndexedItem_1">IndexedItem(T)</a></td><td>
Represents an element associated with its index in a sequence.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Collections_Suffix">Suffix</a></td><td>
Suffix of the SuffixTree</td></tr><tr><td>![Protected structure](media/protstructure.gif "Protected structure")</td><td><a href="T_CodeJam_Collections_SuffixTreeBase_Node">SuffixTreeBase.Node</a></td><td>
A suffix tree edge combined with the end node</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_CodeJam_Collections_ILazyDictionary_2">ILazyDictionary(TKey, TValue)</a></td><td>
Dictionary with lazy values initialization.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_CodeJam_Collections_DictionaryDuplicate">DictionaryDuplicate</a></td><td>
Defines behavior for duplicates in lookup source</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_CodeJam_Collections_QueryRangeBoundaries">QueryRangeBoundaries</a></td><td>
Marks boundaries that should be checked for inifinte (`null` values)</td></tr></table>&nbsp;
