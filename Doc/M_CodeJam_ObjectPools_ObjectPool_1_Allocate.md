# ObjectPool(*T*).Allocate Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Produces an instance.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public T Allocate()
```

**VB**<br />
``` VB
<NotNullAttribute>
<PureAttribute>
Public Function Allocate As T
```

**F#**<br />
``` F#
[<NotNullAttribute>]
[<PureAttribute>]
member Allocate : unit -> 'T 

```


#### Return Value
Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">*T*</a><br />\[Missing <returns> documentation for "M:CodeJam.ObjectPools.ObjectPool`1.Allocate"\]

## Remarks
Search strategy is a simple linear probing which is chosen for it cache-friendliness. Note that Free will try to store recycled objects close to the start thus statistically reducing how far we will typically search.

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool(T) Class</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />