# ValueOneOf(*T1*, *T2*, *T3*, *T4*).GetValue(*TResult*) Method 
 

Calls func for actual type argument and returns calculated value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public TResult GetValue<TResult>(
	Func<T1, TResult> case1Selector,
	Func<T2, TResult> case2Selector,
	Func<T3, TResult> case3Selector,
	Func<T4, TResult> case4Selector
)

```

**VB**<br />
``` VB
Public Function GetValue(Of TResult) ( 
	case1Selector As Func(Of T1, TResult),
	case2Selector As Func(Of T2, TResult),
	case3Selector As Func(Of T3, TResult),
	case4Selector As Func(Of T4, TResult)
) As TResult
```

**F#**<br />
``` F#
abstract GetValue : 
        case1Selector : Func<'T1, 'TResult> * 
        case2Selector : Func<'T2, 'TResult> * 
        case3Selector : Func<'T3, 'TResult> * 
        case4Selector : Func<'T4, 'TResult> -> 'TResult 
override GetValue : 
        case1Selector : Func<'T1, 'TResult> * 
        case2Selector : Func<'T2, 'TResult> * 
        case3Selector : Func<'T3, 'TResult> * 
        case4Selector : Func<'T4, 'TResult> -> 'TResult 
```


#### Parameters
&nbsp;<dl><dt>case1Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_4">*T1*</a>, *TResult*)<br />Calculation function for *T1*</dd><dt>case2Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_4">*T2*</a>, *TResult*)<br />Calculation function for *T2*</dd><dt>case3Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_4">*T3*</a>, *TResult*)<br />Calculation function for *T3*</dd><dt>case4Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_4">*T4*</a>, *TResult*)<br />Calculation function for *T4*</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:CodeJam.ValueOneOf`4.GetValue``1(System.Func{`0,``0},System.Func{`1,``0},System.Func{`2,``0},System.Func{`3,``0})"\]</dd></dl>

#### Return Value
Type: *TResult*<br />Calculated value.

#### Implements
<a href="M_CodeJam_IOneOf_4_GetValue__1">IOneOf(T1, T2, T3, T4).GetValue(TResult)(Func(T1, TResult), Func(T2, TResult), Func(T3, TResult), Func(T4, TResult))</a><br />

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_4">ValueOneOf(T1, T2, T3, T4) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />