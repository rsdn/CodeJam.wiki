# InfoOf.Property(*T*, *TValue*) Method (Expression(Func(*T*, *TValue*)))
 

Returns the property.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static PropertyInfo Property<T, TValue>(
	Expression<Func<T, TValue>> expression
)

```

**VB**<br />
``` VB
Public Shared Function Property(Of T, TValue) ( 
	expression As Expression(Of Func(Of T, TValue))
) As PropertyInfo
```

**F#**<br />
``` F#
static member Property : 
        expression : Expression<Func<'T, 'TValue>> -> PropertyInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*T*, *TValue*))<br />The expression to analyze.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Reflection.InfoOf.Property``2(System.Linq.Expressions.Expression{System.Func{``0,``1}})"\]</dd><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "M:CodeJam.Reflection.InfoOf.Property``2(System.Linq.Expressions.Expression{System.Func{``0,``1}})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="Overload_CodeJam_Reflection_InfoOf_Property">Property Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />