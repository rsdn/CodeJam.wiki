# InfoOf.Method(*T*) Method (Expression(Action(*T*)))
 

Returns the method.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static MethodInfo Method<T>(
	Expression<Action<T>> expression
)

```

**VB**<br />
``` VB
Public Shared Function Method(Of T) ( 
	expression As Expression(Of Action(Of T))
) As MethodInfo
```

**F#**<br />
``` F#
static member Method : 
        expression : Expression<Action<'T>> -> MethodInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(*T*))<br />The expression to analyze.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Reflection.InfoOf.Method``1(System.Linq.Expressions.Expression{System.Action{``0}})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="Overload_CodeJam_Reflection_InfoOf_Method">Method Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />