# SharedPoolExtensions.GetPooledObject(*TItem*) Method (ObjectPool(HashSet(*TItem*)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets an <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> from the specified pool that can be released automatically.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static PooledObject<HashSet<TItem>> GetPooledObject<TItem>(
	[NotNullAttribute] this ObjectPool<HashSet<TItem>> pool
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function GetPooledObject(Of TItem) ( 
	<NotNullAttribute> pool As ObjectPool(Of HashSet(Of TItem))
) As PooledObject(Of HashSet(Of TItem))
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member GetPooledObject : 
        [<NotNullAttribute>] pool : ObjectPool<HashSet<'TItem>> -> PooledObject<HashSet<'TItem>> 

```


#### Parameters
&nbsp;<dl><dt>pool</dt><dd>Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">CodeJam.ObjectPools.ObjectPool</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(*TItem*))<br />The object pool to allocate from.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TItem</dt><dd /></dl>

#### Return Value
Type: <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(*TItem*))<br />The <a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a> instance.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(*TItem*)). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_SharedPoolExtensions">SharedPoolExtensions Class</a><br /><a href="Overload_CodeJam_ObjectPools_SharedPoolExtensions_GetPooledObject">GetPooledObject Overload</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />