# SharedPools.BigDefault(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

The pool that uses default constructor with 100 elements pooled

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
public static ObjectPool<T> BigDefault<T>()
where T : class, new()

```

**VB**<br />
``` VB
<NotNullAttribute>
Public Shared Function BigDefault(Of T As {Class, New}) As ObjectPool(Of T)
```

**F#**<br />
``` F#
[<NotNullAttribute>]
static member BigDefault : unit -> ObjectPool<'T>  when 'T : not struct, new()

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool</a>(*T*)<br />\[Missing <returns> documentation for "M:CodeJam.ObjectPools.SharedPools.BigDefault``1"\]

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_SharedPools">SharedPools Class</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />