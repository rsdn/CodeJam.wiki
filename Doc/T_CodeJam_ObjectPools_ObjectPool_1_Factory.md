# ObjectPool(*T*).Factory Delegate
 _**\[This is preliminary documentation and is subject to change.\]**_

\[Missing <summary> documentation for "T:CodeJam.ObjectPools.ObjectPool`1.Factory"\]

**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public delegate T Factory()
```

**VB**<br />
``` VB
Public Delegate Function Factory As T
```

**F#**<br />
``` F#
type Factory = 
    delegate of unit -> 'T
```


#### Return Value
Type: <a href="T_CodeJam_ObjectPools_ObjectPool_1">*T*</a>

## Remarks
Not using System.Func{T} because this file is linked into the (debugger) Formatter, which does not have that type (since it compiles against .NET 2.0).

## See Also


#### Reference
<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />