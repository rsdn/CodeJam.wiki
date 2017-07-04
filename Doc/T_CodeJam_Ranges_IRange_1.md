# IRange(*T*) Interface
 

Common interface for different range implementations

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public interface IRange<T>

```

**VB**<br />
``` VB
Public Interface IRange(Of T)
```

**F#**<br />
``` F#
type IRange<'T> =  interface end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value. Should implement  or .</dd></dl>&nbsp;
The IRange(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_IRange_1_From">From</a></td><td>
Boundary From. Limits the values from the left.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_IRange_1_IsEmpty">IsEmpty</a></td><td>
The range is empty, ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_IRange_1_IsNotEmpty">IsNotEmpty</a></td><td>
The range is NOT empty, ≠ ∅</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_IRange_1_To">To</a></td><td>
Boundary To. Limits the values from the right.</td></tr></table>&nbsp;
<a href="#irange(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">System.IComparable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">System.IComparable</a><br />