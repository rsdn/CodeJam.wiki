# ObjectPool(*T*) Constructor (Func(*T*), Int32)
 

Initializes a new instance of the <a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool(T)</a> class with the specified pool size.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public ObjectPool(
	Func<T> factory,
	int size
)
```

**VB**<br />
``` VB
Public Sub New ( 
	factory As Func(Of T),
	size As Integer
)
```

**F#**<br />
``` F#
new : 
        factory : Func<'T> * 
        size : int -> ObjectPool
```


#### Parameters
&nbsp;<dl><dt>factory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="T_CodeJam_ObjectPools_ObjectPool_1">*T*</a>)<br />The instance factory.</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The pool size.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool(T) Class</a><br /><a href="Overload_CodeJam_ObjectPools_ObjectPool_1__ctor">ObjectPool(T) Overload</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />