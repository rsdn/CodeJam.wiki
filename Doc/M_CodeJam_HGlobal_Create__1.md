# HGlobal.Create(*T*) Method 
 

Create a new HGlobal with sizeof().

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static HGlobalScope<T> Create<T>()
where T : struct, new()

```

**VB**<br />
``` VB
Public Shared Function Create(Of T As {Structure, New}) As HGlobalScope(Of T)
```

**F#**<br />
``` F#
static member Create : unit -> HGlobalScope<'T>  when 'T : struct, new()

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.HGlobal.Create``1"\]</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_HGlobalScope_1">HGlobalScope</a>(*T*)<br /><a href="T_CodeJam_HGlobalScope_1">HGlobalScope(T)</a> instance

## See Also


#### Reference
<a href="T_CodeJam_HGlobal">HGlobal Class</a><br /><a href="Overload_CodeJam_HGlobal_Create">Create Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />