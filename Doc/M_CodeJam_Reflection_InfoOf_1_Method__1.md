# InfoOf(*T*).Method(*TResult*) Method (Expression(Func(*T*, *TResult*)))
 

Returns the method.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static MethodInfo Method<TResult>(
	Expression<Func<T, TResult>> expression
)

```

**VB**<br />
``` VB
Public Shared Function Method(Of TResult) ( 
	expression As Expression(Of Func(Of T, TResult))
) As MethodInfo
```

**F#**<br />
``` F#
static member Method : 
        expression : Expression<Func<'T, 'TResult>> -> MethodInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Reflection_InfoOf_1">*T*</a>, *TResult*))<br />The expression to analyze.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:CodeJam.Reflection.InfoOf`1.Method``1(System.Linq.Expressions.Expression{System.Func{`0,``0}})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf_1">InfoOf(T) Class</a><br /><a href="Overload_CodeJam_Reflection_InfoOf_1_Method">Method Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />