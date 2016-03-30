# ObjectPool(*T*) Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Generic implementation of object pooling pattern with predefined pool size limit. The main purpose is that limited number of frequently used objects can be kept in the pool for further recycling. Notes: 1) it is not the goal to keep all returned objects. Pool is not meant for storage. If there is no space in the pool, extra returned objects will be dropped. 2) it is implied that if object was obtained from a pool, the caller will return it back in a relatively short time. Keeping checked out objects for long durations is ok, but reduces usefulness of pooling. Just new up your own. Not returning objects to the pool in not detrimental to the pool's work, but is a bad practice. Rationale: If there is no intent for reusing the object, do not use pool - just use "new".


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.ObjectPools.ObjectPool(T)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public class ObjectPool<T>
where T : class

```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public Class ObjectPool(Of T As Class)
```

**F#**<br />
``` F#
[<PublicAPIAttribute>]
type ObjectPool<'T when 'T : not struct> =  class end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>&nbsp;
The ObjectPool(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ObjectPools_ObjectPool_1__ctor">ObjectPool(T)(ObjectPool(T).Factory)</a></td><td>
Initializes a new instance of the ObjectPool(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ObjectPools_ObjectPool_1__ctor_1">ObjectPool(T)(ObjectPool(T).Factory, Int32)</a></td><td>
Initializes a new instance of the ObjectPool(T) class with the specified pool size.</td></tr></table>&nbsp;
<a href="#objectpool(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ObjectPools_ObjectPool_1_Allocate">Allocate</a></td><td>
Produces an instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ObjectPools_ObjectPool_1_ForgetTrackedObject">ForgetTrackedObject</a></td><td>
Removes an object from leak tracking. This is called when an object is returned to the pool. It may also be explicitly called if an object allocated from the pool is intentionally not being returned to the pool. This can be of use with pooled arrays if the consumer wants to return a larger array to the pool than was originally allocated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ObjectPools_ObjectPool_1_Free">Free</a></td><td>
Returns objects to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#objectpool(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject__1_4">GetPooledObject(T)()</a></td><td>Overloaded.  
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.
 (Defined by <a href="T_CodeJam_ObjectPools_SharedPoolExtensions">SharedPoolExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject__1_5">GetPooledObject(T)(Action(ObjectPool(T), T))</a></td><td>Overloaded.  
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.
 (Defined by <a href="T_CodeJam_ObjectPools_SharedPoolExtensions">SharedPoolExtensions</a>.)</td></tr></table>&nbsp;
<a href="#objectpool(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />