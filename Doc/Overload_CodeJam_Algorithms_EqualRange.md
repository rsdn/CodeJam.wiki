# Algorithms.EqualRange Method 
 _**\[This is preliminary documentation and is subject to change.\]**_


## Overload List
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_EqualRange__1">EqualRange(TElement)(IList(TElement), TElement)</a></td><td>
Returns the tuple of [i, j] where i is the smallest index in the range [0, list.Count - 1] such that list[i] >= value or list.Count if no such i exists j is the smallest index in the range [0, list.Count - 1] such that list[i] > value or list.Count if no such j exists 

## Remarks
Comparer<T>.Default is being used for comparison</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_EqualRange__1_1">EqualRange(TElement)(IList(TElement), TElement, Int32)</a></td><td>
Returns the tuple of [i, j] where i is the smallest index in the range [from, list.Count - 1] such that list[i] >= value or list.Count if no such i exists j is the smallest index in the range [from, list.Count - 1] such that list[i] > value or list.Count if no such j exists 

## Remarks
Comparer<T>.Default is being used for comparison</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_EqualRange__2">EqualRange(TElement, TValue)(IList(TElement), TValue, Func(TElement, TValue, Int32))</a></td><td>
Returns the tuple of [i, j] where i is the smallest index in the range [0, list.Count - 1] such that list[i] >= value or list.Count if no such i exists j is the smallest index in the range [0, list.Count - 1] such that list[i] > value or list.Count if no such j exists</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Algorithms_EqualRange__2_1">EqualRange(TElement, TValue)(IList(TElement), TValue, Int32, Int32, Func(TElement, TValue, Int32))</a></td><td>
Returns the tuple of [i, j] where i is the smallest index in the range [from, to - 1] such that list[i] >= value or "to" if no such i exists j is the smallest index in the range [from, to - 1] such that list[i] > value or "to" if no such j exists</td></tr></table>&nbsp;
<a href="#algorithms.equalrange-method">Back to Top</a>

## See Also


#### Reference
<a href="T_CodeJam_Algorithms">Algorithms Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />