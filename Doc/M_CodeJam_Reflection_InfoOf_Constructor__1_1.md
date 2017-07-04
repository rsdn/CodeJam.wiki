# InfoOf.Constructor(*T*) Method (Expression(Func(*T*)))
 

Returns the constructor.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ConstructorInfo Constructor<T>(
	Expression<Func<T>> expression
)

```

**VB**<br />
``` VB
Public Shared Function Constructor(Of T) ( 
	expression As Expression(Of Func(Of T))
) As ConstructorInfo
```

**F#**<br />
``` F#
static member Constructor : 
        expression : Expression<Func<'T>> -> ConstructorInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(*T*))<br />The expression to analyze.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Reflection.InfoOf.Constructor``1(System.Linq.Expressions.Expression{System.Func{``0}})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b89d2dac" target="_blank">ConstructorInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/b89d2dac" target="_blank">ConstructorInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="Overload_CodeJam_Reflection_InfoOf_Constructor">Constructor Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />