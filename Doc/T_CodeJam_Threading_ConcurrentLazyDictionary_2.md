# ConcurrentLazyDictionary(*TKey*, *TValue*) Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Dictionary with lazy values initialization.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Threading.ConcurrentLazyDictionary(TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public class ConcurrentLazyDictionary<TKey, TValue> : ILazyDictionary<TKey, TValue>

```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public Class ConcurrentLazyDictionary(Of TKey, TValue)
	Implements ILazyDictionary(Of TKey, TValue)
```

**F#**<br />
``` F#
[<PublicAPIAttribute>]
type ConcurrentLazyDictionary<'TKey, 'TValue> =  
    class
        interface ILazyDictionary<'TKey, 'TValue>
    end
```


#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd /><dt>TValue</dt><dd /></dl>&nbsp;
The ConcurrentLazyDictionary(TKey, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2__ctor">ConcurrentLazyDictionary(TKey, TValue)(Func(TKey, TValue))</a></td><td>
Initiailze instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2__ctor_1">ConcurrentLazyDictionary(TKey, TValue)(Func(TKey, TValue), IEqualityComparer(TKey))</a></td><td>
Initialize instance.</td></tr></table>&nbsp;
<a href="#concurrentlazydictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2_Clear">Clear</a></td><td>
Clears all created values</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2_Get">Get</a></td><td>
Returns existing value associated to a key, or creates new.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#concurrentlazydictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Remarks
Thread safe.

## See Also


#### Reference
<a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />