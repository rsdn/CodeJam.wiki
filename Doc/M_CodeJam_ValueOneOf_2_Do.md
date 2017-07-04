# ValueOneOf(*T1*, *T2*).Do Method 
 

Calls action for actual type argument.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public void Do(
	Action<T1> case1Action,
	Action<T2> case2Action
)
```

**VB**<br />
``` VB
Public Sub Do ( 
	case1Action As Action(Of T1),
	case2Action As Action(Of T2)
)
```

**F#**<br />
``` F#
abstract Do : 
        case1Action : Action<'T1> * 
        case2Action : Action<'T2> -> unit 
override Do : 
        case1Action : Action<'T1> * 
        case2Action : Action<'T2> -> unit 
```


#### Parameters
&nbsp;<dl><dt>case1Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_2">*T1*</a>)<br />Action for *T1*</dd><dt>case2Action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_ValueOneOf_2">*T2*</a>)<br />Action for *T2*</dd></dl>

#### Implements
<a href="M_CodeJam_IOneOf_2_Do">IOneOf(T1, T2).Do(Action(T1), Action(T2))</a><br />

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_2">ValueOneOf(T1, T2) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />