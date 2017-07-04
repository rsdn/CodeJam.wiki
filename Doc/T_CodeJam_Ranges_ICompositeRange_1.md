# ICompositeRange(*T*) Interface
 

Common interface for different composite range implementations

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public interface ICompositeRange<T>

```

**VB**<br />
``` VB
Public Interface ICompositeRange(Of T)
```

**F#**<br />
``` F#
type ICompositeRange<'T> =  interface end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value. Should implement  or .</dd></dl>&nbsp;
The ICompositeRange(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_ICompositeRange_1_ContainingRange">ContainingRange</a></td><td>
Range that contains all subranges.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_ICompositeRange_1_IsEmpty">IsEmpty</a></td><td>
The composite range is empty, ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_ICompositeRange_1_IsNotEmpty">IsNotEmpty</a></td><td>
The composite range is NOT empty, ≠ ∅</td></tr></table>&nbsp;
<a href="#icompositerange(*t*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_ICompositeRange_1_GetMergedRanges">GetMergedRanges</a></td><td>
Returns a sequence of merged subranges. Should be used for operations over the ranges.</td></tr></table>&nbsp;
<a href="#icompositerange(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">System.IComparable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">System.IComparable</a><br />