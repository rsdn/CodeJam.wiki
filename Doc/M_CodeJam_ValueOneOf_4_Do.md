# ValueOneOf(*T1*, *T2*, *T3*, *T4*).Do Method 
 

Calls action for actual type argument.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public void Do(
	Action<T1> case1Action,
	Action<T2> case2Action,
	Action<T3> case3Action,
	Action<T4> case4Action
)
```

**VB**<br />
``` VB
Public Sub Do ( 
	case1Action As Action(Of T1),
	case2Action As Action(Of T2),
	case3Action As Action(Of T3),
	case4Action As Action(Of T4)
)
```

**F#**<br />
``` F#
abstract Do : 
        case1Action : Action<'T1> * 
        case2Action : Action<'T2> * 
        case3Action : Action<'T3> * 
        case4Action : Action<'T4> -> unit 
override Do : 
        case1Action : Action<'T1> * 
        case2Action : Action<'T2> * 
        case3Action : Action<'T3> * 
        case4Action : Action<'T4> -> unit 
```


#### Parameters
&nbsp;<dl><dt>case1Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_4">*T1*</a>)<br />Action for *T1*</dd><dt>case2Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_4">*T2*</a>)<br />Action for *T2*</dd><dt>case3Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_4">*T3*</a>)<br />Action for *T3*</dd><dt>case4Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_4">*T4*</a>)<br />Action for *T4*</dd></dl>

#### Implements
<a href="M_CodeJam_IOneOf_4_Do">IOneOf(T1, T2, T3, T4).Do(Action(T1), Action(T2), Action(T3), Action(T4))</a><br />

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_4">ValueOneOf(T1, T2, T3, T4) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />