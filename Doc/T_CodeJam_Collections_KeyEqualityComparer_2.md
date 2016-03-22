# KeyEqualityComparer(*T*, *TKey*) Class
 _**\[This is preliminary documentation and is subject to change.\]**_

An implementation of the <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> interface for compare values by comparing their extracted key values.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Collections.KeyEqualityComparer(T, TKey)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class KeyEqualityComparer<T, TKey> : IEqualityComparer<T>

```

**VB**<br />
``` VB
Public NotInheritable Class KeyEqualityComparer(Of T, TKey)
	Implements IEqualityComparer(Of T)
```

**F#**<br />
``` F#
[<SealedAttribute>]
type KeyEqualityComparer<'T, 'TKey> =  
    class
        interface IEqualityComparer<'T>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:CodeJam.Collections.KeyEqualityComparer`2"\]</dd><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "T:CodeJam.Collections.KeyEqualityComparer`2"\]</dd></dl>&nbsp;
The KeyEqualityComparer(T, TKey) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_KeyEqualityComparer_2__ctor">KeyEqualityComparer(T, TKey)(Func(T, TKey))</a></td><td>
Initializes a new instance of the KeyEqualityComparer(T, TKey).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_KeyEqualityComparer_2__ctor_1">KeyEqualityComparer(T, TKey)(Func(T, TKey), IEqualityComparer(TKey))</a></td><td>
Initializes a new instance of the KeyEqualityComparer(T, TKey).</td></tr></table>&nbsp;
<a href="#keyequalitycomparer(*t*,-*tkey*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Collections_KeyEqualityComparer_2_Comparer">Comparer</a></td><td>
Gets the equality comparer to use to compare the keys.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Collections_KeyEqualityComparer_2_KeySelector">KeySelector</a></td><td>
Gets the function to extract the key for each element.</td></tr></table>&nbsp;
<a href="#keyequalitycomparer(*t*,-*tkey*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_KeyEqualityComparer_2_Equals">Equals(T, T)</a></td><td>
Determines whether the specified objects are equal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode()</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_KeyEqualityComparer_2_GetHashCode">GetHashCode(T)</a></td><td>
Returns a hash code for the specified object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#keyequalitycomparer(*t*,-*tkey*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />