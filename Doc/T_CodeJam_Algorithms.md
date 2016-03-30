# Algorithms Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Miscellaneous algorithms


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Algorithms<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class Algorithms
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PublicAPIAttribute>
Public NotInheritable Class Algorithms
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
[<PublicAPIAttribute>]
type Algorithms =  class end
```

The Algorithms type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_EqualRange__1">EqualRange(TElement)(IList(TElement), TElement)</a></td><td>
Returns the tuple of [i, j] where i is the smallest index in the range [0, list.Count - 1] such that list[i] >= value or list.Count if no such i exists j is the smallest index in the range [0, list.Count - 1] such that list[i] > value or list.Count if no such j exists 

## Remarks
Comparer<T>.Default is being used for comparison</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_EqualRange__1_1">EqualRange(TElement)(IList(TElement), TElement, Int32)</a></td><td>
Returns the tuple of [i, j] where i is the smallest index in the range [from, list.Count - 1] such that list[i] >= value or list.Count if no such i exists j is the smallest index in the range [from, list.Count - 1] such that list[i] > value or list.Count if no such j exists 

## Remarks
Comparer<T>.Default is being used for comparison</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_EqualRange__2">EqualRange(TElement, TValue)(IList(TElement), TValue, Func(TElement, TValue, Int32))</a></td><td>
Returns the tuple of [i, j] where i is the smallest index in the range [0, list.Count - 1] such that list[i] >= value or list.Count if no such i exists j is the smallest index in the range [0, list.Count - 1] such that list[i] > value or list.Count if no such j exists</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_EqualRange__2_1">EqualRange(TElement, TValue)(IList(TElement), TValue, Int32, Int32, Func(TElement, TValue, Int32))</a></td><td>
Returns the tuple of [i, j] where i is the smallest index in the range [from, to - 1] such that list[i] >= value or "to" if no such i exists j is the smallest index in the range [from, to - 1] such that list[i] > value or "to" if no such j exists</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_LowerBound__1">LowerBound(TElement)(IList(TElement), TElement)</a></td><td>
Returns the minimum index i in the range [0, list.Count - 1] such that list[i] >= value or list.Count if no such i exists 

## Remarks
Comparer<T>.Default is being used for comparison</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_LowerBound__1_1">LowerBound(TElement)(IList(TElement), TElement, Int32)</a></td><td>
Returns the minimum index i in the range [from, list.Count - 1] such that list[i] >= value or list.Count if no such i exists 

## Remarks
Comparer<T>.Default is being used for comparison</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_LowerBound__2">LowerBound(TElement, TValue)(IList(TElement), TValue, Func(TElement, TValue, Int32))</a></td><td>
Returns the minimum index i in the range [0, list.Count - 1] such that list[i] >= value or list.Count if no such i exists</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_LowerBound__2_1">LowerBound(TElement, TValue)(IList(TElement), TValue, Int32, Int32, Func(TElement, TValue, Int32))</a></td><td>
Returns the minimum index i in the range [from, to - 1] such that list[i] >= value or "to" if no such i exists</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_Memoize__2">Memoize(TArg, TResult)(Func(TArg, TResult), Boolean)</a></td><td>
Caches function value for specific argument.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_Memoize__2_1">Memoize(TArg, TResult)(Func(TArg, TResult), IEqualityComparer(TArg), Boolean)</a></td><td>
Caches function value for specific argument.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_Memoize__3">Memoize(TArg1, TArg2, TResult)(Func(TArg1, TArg2, TResult), Boolean)</a></td><td>
Caches function value for specific arguments.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_Memoize__4">Memoize(TArg1, TArg2, TArg3, TResult)(Func(TArg1, TArg2, TArg3, TResult), Boolean)</a></td><td>
Caches function value for specific arguments.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_Memoize__5">Memoize(TArg1, TArg2, TArg3, TArg4, TResult)(Func(TArg1, TArg2, TArg3, TArg4, TResult), Boolean)</a></td><td>
Caches function value for specific arguments.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_Memoize__6">Memoize(TArg1, TArg2, TArg3, TArg4, TArg5, TResult)(Func(TArg1, TArg2, TArg3, TArg4, TArg5, TResult), Boolean)</a></td><td>
Caches function value for specific arguments.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_PartitionPoint__1_2">PartitionPoint(T)(IList(T), Predicate(T))</a></td><td>
Returns the index i in the range [0, list.Count - 1] such that predicate(list[j]) = true for j < i and predicate(list[k]) = false for k >= i or list.Count if no such i exists 

## Remarks
The list should be partitioned according to the predicate</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_PartitionPoint__1_1">PartitionPoint(T)(IList(T), Int32, Predicate(T))</a></td><td>
Returns the index i in the range [from, list.Count - 1] such that predicate(list[j]) = true for j < i and predicate(list[k]) = false for k >= i or list.Count if no such i exists 

## Remarks
The list should be partitioned according to the predicate</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_PartitionPoint__1">PartitionPoint(T)(IList(T), Int32, Int32, Predicate(T))</a></td><td>
Returns the index i in the range [from, to - 1] such that predicate(list[j]) = true for j < i and predicate(list[k]) = false for k >= i or "to" if no such i exists 

## Remarks
The list should be partitioned according to the predicate</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_Swap__1">Swap(T)</a></td><td>
Swaps two objects</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_UpperBound__1">UpperBound(TElement)(IList(TElement), TElement)</a></td><td>
Returns the minimum index i in the range [0, list.Count - 1] such that list[i] > value or list.Count if no such i exists 

## Remarks
Comparer<T>.Default is being used for comparison</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_UpperBound__1_1">UpperBound(TElement)(IList(TElement), TElement, Int32)</a></td><td>
Returns the minimum index i in the range [from, list.Count - 1] such that list[i] > value or list.Count if no such i exists 

## Remarks
Comparer<T>.Default is being used for comparison</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_UpperBound__2">UpperBound(TElement, TValue)(IList(TElement), TValue, Func(TElement, TValue, Int32))</a></td><td>
Returns the minimum index i in the range [0, list.Count - 1] such that list[i] > value or list.Count if no such i exists</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_UpperBound__2_1">UpperBound(TElement, TValue)(IList(TElement), TValue, Int32, Int32, Func(TElement, TValue, Int32))</a></td><td>
Returns the minimum index i in the range [from, to - 1] such that list[i] > value or "to" if no such i exists</td></tr></table>&nbsp;
<a href="#algorithms-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />