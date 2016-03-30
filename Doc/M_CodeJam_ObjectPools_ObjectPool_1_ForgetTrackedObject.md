# ObjectPool(*T*).ForgetTrackedObject Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Removes an object from leak tracking. This is called when an object is returned to the pool. It may also be explicitly called if an object allocated from the pool is intentionally not being returned to the pool. This can be of use with pooled arrays if the consumer wants to return a larger array to the pool than was originally allocated.

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public void ForgetTrackedObject(
	T old,
	T replacement = null
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Sub ForgetTrackedObject ( 
	old As T,
	Optional replacement As T = Nothing
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
member ForgetTrackedObject : 
        old : 'T * 
        ?replacement : 'T 
(* Defaults:
        let _replacement = defaultArg replacement null
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>old</dt><dd>Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">*T*</a><br />\[Missing <param name="old"/> documentation for "M:CodeJam.ObjectPools.ObjectPool`1.ForgetTrackedObject(`0,`0)"\]</dd><dt>replacement (Optional)</dt><dd>Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">*T*</a><br />\[Missing <param name="replacement"/> documentation for "M:CodeJam.ObjectPools.ObjectPool`1.ForgetTrackedObject(`0,`0)"\]</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool(T) Class</a><br /><a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />