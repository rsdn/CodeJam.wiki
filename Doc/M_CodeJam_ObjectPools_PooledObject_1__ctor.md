# PooledObject(*T*) Constructor (ObjectPool(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public PooledObject(
	[NotNullAttribute] ObjectPool<T> pool
)
```

**VB**<br />
``` VB
Public Sub New ( 
	<NotNullAttribute> pool As ObjectPool(Of T)
)
```

**F#**<br />
``` F#
new : 
        [<NotNullAttribute>] pool : ObjectPool<'T> -> PooledObject
```


#### Parameters
&nbsp;<dl><dt>pool</dt><dd>Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">CodeJam.ObjectPools.ObjectPool</a>(<a href="T_CodeJam_ObjectPools_PooledObject_1">*T*</a>)<br />The object pool.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T) Structure</a><br /><a href="Overload_CodeJam_ObjectPools_PooledObject_1__ctor">PooledObject(T) Overload</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />