# InfoOf.Property(*TValue*) Method (Expression(Func(*TValue*)))
 

Returns the property.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static PropertyInfo Property<TValue>(
	Expression<Func<TValue>> expression
)

```

**VB**<br />
``` VB
Public Shared Function Property(Of TValue) ( 
	expression As Expression(Of Func(Of TValue))
) As PropertyInfo
```

**F#**<br />
``` F#
static member Property : 
        expression : Expression<Func<'TValue>> -> PropertyInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(*TValue*))<br />The expression to analyze.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "M:CodeJam.Reflection.InfoOf.Property``1(System.Linq.Expressions.Expression{System.Func{``0}})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="Overload_CodeJam_Reflection_InfoOf_Property">Property Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />