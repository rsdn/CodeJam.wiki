# ObjectPool(*T*).Free Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns objects to the pool.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Free(
	[NotNullAttribute] T obj
)
```

**VB**<br />
``` VB
Public Sub Free ( 
	<NotNullAttribute> obj As T
)
```

**F#**<br />
``` F#
member Free : 
        [<NotNullAttribute>] obj : 'T -> unit 

```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">*T*</a><br />\[Missing <param name="obj"/> documentation for "M:CodeJam.ObjectPools.ObjectPool`1.Free(`0)"\]</dd></dl>

## Remarks
Search strategy is a simple linear probing which is chosen for it cache-friendliness. Note that Free will try to store recycled objects close to the start thus statistically reducing how far we will typically search in Allocate.

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool(T) Class</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />