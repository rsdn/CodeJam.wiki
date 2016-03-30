# PooledObject(*T*) Constructor (ObjectPool(*T*), Func(ObjectPool(*T*), *T*), Action(ObjectPool(*T*), *T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public PooledObject(
	[NotNullAttribute] ObjectPool<T> pool,
	[NotNullAttribute] Func<ObjectPool<T>, T> allocator,
	[NotNullAttribute] Action<ObjectPool<T>, T> releaser
)
```

**VB**<br />
``` VB
Public Sub New ( 
	<NotNullAttribute> pool As ObjectPool(Of T),
	<NotNullAttribute> allocator As Func(Of ObjectPool(Of T), T),
	<NotNullAttribute> releaser As Action(Of ObjectPool(Of T), T)
)
```

**F#**<br />
``` F#
new : 
        [<NotNullAttribute>] pool : ObjectPool<'T> * 
        [<NotNullAttribute>] allocator : Func<ObjectPool<'T>, 'T> * 
        [<NotNullAttribute>] releaser : Action<ObjectPool<'T>, 'T> -> PooledObject
```


#### Parameters
&nbsp;<dl><dt>pool</dt><dd>Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">CodeJam.ObjectPools.ObjectPool</a>(<a href="T_CodeJam_ObjectPools_PooledObject_1">*T*</a>)<br />The object pool.</dd><dt>allocator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool</a>(<a href="T_CodeJam_ObjectPools_PooledObject_1">*T*</a>), <a href="T_CodeJam_ObjectPools_PooledObject_1">*T*</a>)<br />Th function to allocate object from the specified pool.</dd><dt>releaser</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">System.Action</a>(<a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool</a>(<a href="T_CodeJam_ObjectPools_PooledObject_1">*T*</a>), <a href="T_CodeJam_ObjectPools_PooledObject_1">*T*</a>)<br />The function to release object.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T) Structure</a><br /><a href="Overload_CodeJam_ObjectPools_PooledObject_1__ctor">PooledObject(T) Overload</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />