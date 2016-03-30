# PooledObject(*T*) Structure
 _**\[This is preliminary documentation and is subject to change.\]**_

The RAII object to automatically release pooled object when its owning pool.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public struct PooledObject<T> : IDisposable
where T : class

```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public Structure PooledObject(Of T As Class)
	Implements IDisposable
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<PublicAPIAttribute>]
type PooledObject<'T when 'T : not struct> =  
    struct
        interface IDisposable
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>&nbsp;
The PooledObject(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ObjectPools_PooledObject_1__ctor">PooledObject(T)(ObjectPool(T))</a></td><td>
Initializes a new instance of the PooledObject(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ObjectPools_PooledObject_1__ctor_1">PooledObject(T)(ObjectPool(T), Action(ObjectPool(T), T))</a></td><td>
Initializes a new instance of the PooledObject(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ObjectPools_PooledObject_1__ctor_2">PooledObject(T)(ObjectPool(T), Func(ObjectPool(T), T), Action(ObjectPool(T), T))</a></td><td>
Initializes a new instance of the PooledObject(T) class.</td></tr></table>&nbsp;
<a href="#pooledobject(*t*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_ObjectPools_PooledObject_1_Object">Object</a></td><td>
Gets the object instance.</td></tr></table>&nbsp;
<a href="#pooledobject(*t*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ObjectPools_PooledObject_1_Dispose">Dispose</a></td><td>
Returns object to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#pooledobject(*t*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />