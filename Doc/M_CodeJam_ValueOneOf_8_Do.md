# ValueOneOf(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*, *T8*).Do Method 
 

Calls action for actual type argument.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public void Do(
	Action<T1> case1Action,
	Action<T2> case2Action,
	Action<T3> case3Action,
	Action<T4> case4Action,
	Action<T5> case5Action,
	Action<T6> case6Action,
	Action<T7> case7Action,
	Action<T8> case8Action
)
```

**VB**<br />
``` VB
Public Sub Do ( 
	case1Action As Action(Of T1),
	case2Action As Action(Of T2),
	case3Action As Action(Of T3),
	case4Action As Action(Of T4),
	case5Action As Action(Of T5),
	case6Action As Action(Of T6),
	case7Action As Action(Of T7),
	case8Action As Action(Of T8)
)
```

**F#**<br />
``` F#
abstract Do : 
        case1Action : Action<'T1> * 
        case2Action : Action<'T2> * 
        case3Action : Action<'T3> * 
        case4Action : Action<'T4> * 
        case5Action : Action<'T5> * 
        case6Action : Action<'T6> * 
        case7Action : Action<'T7> * 
        case8Action : Action<'T8> -> unit 
override Do : 
        case1Action : Action<'T1> * 
        case2Action : Action<'T2> * 
        case3Action : Action<'T3> * 
        case4Action : Action<'T4> * 
        case5Action : Action<'T5> * 
        case6Action : Action<'T6> * 
        case7Action : Action<'T7> * 
        case8Action : Action<'T8> -> unit 
```


#### Parameters
&nbsp;<dl><dt>case1Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_8">*T1*</a>)<br />Action for *T1*</dd><dt>case2Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_8">*T2*</a>)<br />Action for *T2*</dd><dt>case3Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_8">*T3*</a>)<br />Action for *T3*</dd><dt>case4Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_8">*T4*</a>)<br />Action for *T4*</dd><dt>case5Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_8">*T5*</a>)<br />Action for *T5*</dd><dt>case6Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_8">*T6*</a>)<br />Action for *T6*</dd><dt>case7Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_8">*T7*</a>)<br />Action for *T7*</dd><dt>case8Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_8">*T8*</a>)<br />Action for *T8*</dd></dl>

#### Implements
<a href="M_CodeJam_IOneOf_8_Do">IOneOf(T1, T2, T3, T4, T5, T6, T7, T8).Do(Action(T1), Action(T2), Action(T3), Action(T4), Action(T5), Action(T6), Action(T7), Action(T8))</a><br />

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_8">ValueOneOf(T1, T2, T3, T4, T5, T6, T7, T8) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />