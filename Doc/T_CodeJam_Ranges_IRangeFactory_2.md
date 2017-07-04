# IRangeFactory(*T*, *TRange*) Interface
 

Common factory interface to enable 'derived' range creation. Use case example: preserve the key of the range on range intersection.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public interface IRangeFactory<T, out TRange> : IRange<T>
where TRange : Object, IRange<T>

```

**VB**<br />
``` VB
Public Interface IRangeFactory(Of T, Out TRange As {Object, IRange(Of T)})
	Inherits IRange(Of T)
```

**F#**<br />
``` F#
type IRangeFactory<'T, 'TRange when 'TRange : Object and IRange<'T>> =  
    interface
        interface IRange<'T>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value. Should implement  or .</dd><dt>TRange</dt><dd>The type of the resulting range</dd></dl>&nbsp;
The IRangeFactory(T, TRange) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_IRange_1_From">From</a></td><td>
Boundary From. Limits the values from the left.
 (Inherited from <a href="T_CodeJam_Ranges_IRange_1">IRange(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_IRange_1_IsEmpty">IsEmpty</a></td><td>
The range is empty, ∅.
 (Inherited from <a href="T_CodeJam_Ranges_IRange_1">IRange(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_IRange_1_IsNotEmpty">IsNotEmpty</a></td><td>
The range is NOT empty, ≠ ∅
 (Inherited from <a href="T_CodeJam_Ranges_IRange_1">IRange(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_IRange_1_To">To</a></td><td>
Boundary To. Limits the values from the right.
 (Inherited from <a href="T_CodeJam_Ranges_IRange_1">IRange(T)</a>.)</td></tr></table>&nbsp;
<a href="#irangefactory(*t*,-*trange*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_IRangeFactory_2_CreateRange">CreateRange</a></td><td>
Creates a new instance of the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_IRangeFactory_2_TryCreateRange">TryCreateRange</a></td><td>
Creates a new instance of the range, if possible.</td></tr></table>&nbsp;
<a href="#irangefactory(*t*,-*trange*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">System.IComparable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">System.IComparable</a><br /><a href="T_CodeJam_Ranges_IRange_1">CodeJam.Ranges.IRange(T)</a><br />