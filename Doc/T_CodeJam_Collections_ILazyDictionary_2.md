# ILazyDictionary(*TKey*, *TValue*) Interface
 _**\[This is preliminary documentation and is subject to change.\]**_

Dictionary with lazy values initialization.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public interface ILazyDictionary<in TKey, out TValue>

```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public Interface ILazyDictionary(Of In TKey, Out TValue)
```

**F#**<br />
``` F#
[<PublicAPIAttribute>]
type ILazyDictionary<'TKey, 'TValue> =  interface end
```


#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>Type of key</dd><dt>TValue</dt><dd>Type of value</dd></dl>&nbsp;
The ILazyDictionary(TKey, TValue) type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_ILazyDictionary_2_Clear">Clear</a></td><td>
Clears all created values</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_ILazyDictionary_2_Get">Get</a></td><td>
Returns existing value associated to a key, or creates new.</td></tr></table>&nbsp;
<a href="#ilazydictionary(*tkey*,-*tvalue*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />