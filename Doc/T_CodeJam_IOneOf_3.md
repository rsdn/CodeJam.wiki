# IOneOf(*T1*, *T2*, *T3*) Interface
 

Common interface for <a href="T_CodeJam_OneOf_3">OneOf(T1, T2, T3)</a> and <a href="T_CodeJam_ValueOneOf_3">ValueOneOf(T1, T2, T3)</a>.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public interface IOneOf<T1, T2, T3>

```

**VB**<br />
``` VB
Public Interface IOneOf(Of T1, T2, T3)
```

**F#**<br />
``` F#
type IOneOf<'T1, 'T2, 'T3> =  interface end
```


#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>Type of case 1</dd><dt>T2</dt><dd>Type of case 2</dd><dt>T3</dt><dd>Type of case 3</dd></dl>&nbsp;
The IOneOf(T1, T2, T3) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_IOneOf_3_IsCase1">IsCase1</a></td><td>
Returns `true` if class contains value of type *T1*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_IOneOf_3_IsCase2">IsCase2</a></td><td>
Returns `true` if class contains value of type *T2*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_IOneOf_3_IsCase3">IsCase3</a></td><td>
Returns `true` if class contains value of type *T3*.</td></tr></table>&nbsp;
<a href="#ioneof(*t1*,-*t2*,-*t3*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_IOneOf_3_Do">Do</a></td><td>
Calls action for actual type argument.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_IOneOf_3_GetValue__1">GetValue(TResult)</a></td><td>
Calls func for actual type argument and returns calculated value.</td></tr></table>&nbsp;
<a href="#ioneof(*t1*,-*t2*,-*t3*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />