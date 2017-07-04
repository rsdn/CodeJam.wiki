# ValueOneOf(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*, *T8*).GetValue(*TResult*) Method 
 

Calls func for actual type argument and returns calculated value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public TResult GetValue<TResult>(
	Func<T1, TResult> case1Selector,
	Func<T2, TResult> case2Selector,
	Func<T3, TResult> case3Selector,
	Func<T4, TResult> case4Selector,
	Func<T5, TResult> case5Selector,
	Func<T6, TResult> case6Selector,
	Func<T7, TResult> case7Selector,
	Func<T8, TResult> case8Selector
)

```

**VB**<br />
``` VB
Public Function GetValue(Of TResult) ( 
	case1Selector As Func(Of T1, TResult),
	case2Selector As Func(Of T2, TResult),
	case3Selector As Func(Of T3, TResult),
	case4Selector As Func(Of T4, TResult),
	case5Selector As Func(Of T5, TResult),
	case6Selector As Func(Of T6, TResult),
	case7Selector As Func(Of T7, TResult),
	case8Selector As Func(Of T8, TResult)
) As TResult
```

**F#**<br />
``` F#
abstract GetValue : 
        case1Selector : Func<'T1, 'TResult> * 
        case2Selector : Func<'T2, 'TResult> * 
        case3Selector : Func<'T3, 'TResult> * 
        case4Selector : Func<'T4, 'TResult> * 
        case5Selector : Func<'T5, 'TResult> * 
        case6Selector : Func<'T6, 'TResult> * 
        case7Selector : Func<'T7, 'TResult> * 
        case8Selector : Func<'T8, 'TResult> -> 'TResult 
override GetValue : 
        case1Selector : Func<'T1, 'TResult> * 
        case2Selector : Func<'T2, 'TResult> * 
        case3Selector : Func<'T3, 'TResult> * 
        case4Selector : Func<'T4, 'TResult> * 
        case5Selector : Func<'T5, 'TResult> * 
        case6Selector : Func<'T6, 'TResult> * 
        case7Selector : Func<'T7, 'TResult> * 
        case8Selector : Func<'T8, 'TResult> -> 'TResult 
```


#### Parameters
&nbsp;<dl><dt>case1Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_8">*T1*</a>, *TResult*)<br />Calculation function for *T1*</dd><dt>case2Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_8">*T2*</a>, *TResult*)<br />Calculation function for *T2*</dd><dt>case3Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_8">*T3*</a>, *TResult*)<br />Calculation function for *T3*</dd><dt>case4Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_8">*T4*</a>, *TResult*)<br />Calculation function for *T4*</dd><dt>case5Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_8">*T5*</a>, *TResult*)<br />Calculation function for *T5*</dd><dt>case6Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_8">*T6*</a>, *TResult*)<br />Calculation function for *T6*</dd><dt>case7Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_8">*T7*</a>, *TResult*)<br />Calculation function for *T7*</dd><dt>case8Selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_ValueOneOf_8">*T8*</a>, *TResult*)<br />Calculation function for *T8*</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:CodeJam.ValueOneOf`8.GetValue``1(System.Func{`0,``0},System.Func{`1,``0},System.Func{`2,``0},System.Func{`3,``0},System.Func{`4,``0},System.Func{`5,``0},System.Func{`6,``0},System.Func{`7,``0})"\]</dd></dl>

#### Return Value
Type: *TResult*<br />Calculated value.

#### Implements
<a href="M_CodeJam_IOneOf_8_GetValue__1">IOneOf(T1, T2, T3, T4, T5, T6, T7, T8).GetValue(TResult)(Func(T1, TResult), Func(T2, TResult), Func(T3, TResult), Func(T4, TResult), Func(T5, TResult), Func(T6, TResult), Func(T7, TResult), Func(T8, TResult))</a><br />

## See Also


#### Reference
<a href="T_CodeJam_ValueOneOf_8">ValueOneOf(T1, T2, T3, T4, T5, T6, T7, T8) Structure</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />