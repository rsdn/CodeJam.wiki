# SharedPoolExtensions Class
 _**\[This is preliminary documentation and is subject to change.\]**_

The <a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool(T)</a> extension.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.ObjectPools.SharedPoolExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class SharedPoolExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PublicAPIAttribute>
Public NotInheritable Class SharedPoolExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
[<PublicAPIAttribute>]
type SharedPoolExtensions =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_AllocateAndClear">AllocateAndClear(ObjectPool(StringBuilder))</a></td><td>
Allocates a <a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">StringBuilder</a> and clears a wrapped <a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">StringBuilder</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_AllocateAndClear__1">AllocateAndClear(T)(ObjectPool(HashSet(T)))</a></td><td>
Allocates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> and clears a wrapped <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_AllocateAndClear__1_1">AllocateAndClear(T)(ObjectPool(List(T)))</a></td><td>
Allocates a <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> and clears a wrapped <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_AllocateAndClear__1_2">AllocateAndClear(T)(ObjectPool(Queue(T)))</a></td><td>
Allocates a <a href="http://msdn2.microsoft.com/en-us/library/7977ey2c" target="_blank">Queue(T)</a> and clears a wrapped <a href="http://msdn2.microsoft.com/en-us/library/7977ey2c" target="_blank">Queue(T)</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_AllocateAndClear__1_3">AllocateAndClear(T)(ObjectPool(Stack(T)))</a></td><td>
Allocates a <a href="http://msdn2.microsoft.com/en-us/library/3278tedw" target="_blank">Stack(T)</a> and clears a wrapped <a href="http://msdn2.microsoft.com/en-us/library/3278tedw" target="_blank">Stack(T)</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_AllocateAndClear__2">AllocateAndClear(TKey, TValue)(ObjectPool(Dictionary(TKey, TValue)))</a></td><td>
Allocates a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> and clears a wrapped <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_ClearAndFree">ClearAndFree(ObjectPool(StringBuilder), StringBuilder)</a></td><td>
Clears and returns objects to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_ClearAndFree__1">ClearAndFree(T)(ObjectPool(HashSet(T)), HashSet(T))</a></td><td>
Clears and returns objects to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_ClearAndFree__1_1">ClearAndFree(T)(ObjectPool(List(T)), List(T))</a></td><td>
Clears and returns objects to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_ClearAndFree__1_2">ClearAndFree(T)(ObjectPool(Queue(T)), Queue(T))</a></td><td>
Clears and returns objects to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_ClearAndFree__1_3">ClearAndFree(T)(ObjectPool(Stack(T)), Stack(T))</a></td><td>
Clears and returns objects to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_ClearAndFree__2">ClearAndFree(TKey, TValue)(ObjectPool(Dictionary(TKey, TValue)), Dictionary(TKey, TValue))</a></td><td>
Clears and returns objects to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject">GetPooledObject(ObjectPool(StringBuilder))</a></td><td>
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject__1">GetPooledObject(TItem)(ObjectPool(HashSet(TItem)))</a></td><td>
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject__1_1">GetPooledObject(TItem)(ObjectPool(List(TItem)))</a></td><td>
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject__1_2">GetPooledObject(TItem)(ObjectPool(Queue(TItem)))</a></td><td>
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject__1_3">GetPooledObject(TItem)(ObjectPool(Stack(TItem)))</a></td><td>
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject__1_4">GetPooledObject(T)(ObjectPool(T))</a></td><td>
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject__1_5">GetPooledObject(T)(ObjectPool(T), Action(ObjectPool(T), T))</a></td><td>
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject__2">GetPooledObject(TKey, TValue)(ObjectPool(Dictionary(TKey, TValue)))</a></td><td>
Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.</td></tr></table>&nbsp;
<a href="#sharedpoolextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />