# SharedPoolExtensions.GetPooledObject(*T*) Method (ObjectPool(*T*), Action(ObjectPool(*T*), *T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static PooledObject<T> GetPooledObject<T>(
	[NotNullAttribute] this ObjectPool<T> pool,
	[NotNullAttribute] Action<ObjectPool<T>, T> releaser
)
where T : class

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function GetPooledObject(Of T As Class) ( 
	<NotNullAttribute> pool As ObjectPool(Of T),
	<NotNullAttribute> releaser As Action(Of ObjectPool(Of T), T)
) As PooledObject(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member GetPooledObject : 
        [<NotNullAttribute>] pool : ObjectPool<'T> * 
        [<NotNullAttribute>] releaser : Action<ObjectPool<'T>, 'T> -> PooledObject<'T>  when 'T : not struct

```


#### Parameters
&nbsp;<dl><dt>pool</dt><dd>Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">CodeJam.ObjectPools.ObjectPool</a>(*T*)<br />The object pool to allocate from.</dd><dt>releaser</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">System.Action</a>(<a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool</a>(*T*), *T*)<br />The function to release object.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject</a>(*T*)<br />The <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> instance.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_SharedPoolExtensions">SharedPoolExtensions Class</a><br /><a href="Overload_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject">GetPooledObject Overload</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />