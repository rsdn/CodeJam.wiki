# SharedPoolExtensions.ClearAndFree(*T*) Method (ObjectPool(HashSet(*T*)), HashSet(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Clears and returns objects to the pool.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void ClearAndFree<T>(
	[NotNullAttribute] this ObjectPool<HashSet<T>> pool,
	HashSet<T> set
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub ClearAndFree(Of T) ( 
	<NotNullAttribute> pool As ObjectPool(Of HashSet(Of T)),
	set As HashSet(Of T)
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ClearAndFree : 
        [<NotNullAttribute>] pool : ObjectPool<HashSet<'T>> * 
        set : HashSet<'T> -> unit 

```


#### Parameters
&nbsp;<dl><dt>pool</dt><dd>Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">CodeJam.ObjectPools.ObjectPool</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(*T*))<br />The object pool to return to.</dd><dt>set</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">System.Collections.Generic.HashSet</a>(*T*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> to release.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(*T*)). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_SharedPoolExtensions">SharedPoolExtensions Class</a><br /><a href="Overload_CodeJam_ObjectPools_SharedPoolExtensions_ClearAndFree">ClearAndFree Overload</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />