# InfoOf.Field(*T*, *TValue*) Method (Expression(Func(*T*, *TValue*)))
 

Returns the field.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static FieldInfo Field<T, TValue>(
	Expression<Func<T, TValue>> expression
)

```

**VB**<br />
``` VB
Public Shared Function Field(Of T, TValue) ( 
	expression As Expression(Of Func(Of T, TValue))
) As FieldInfo
```

**F#**<br />
``` F#
static member Field : 
        expression : Expression<Func<'T, 'TValue>> -> FieldInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*T*, *TValue*))<br />The expression to analyze.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Reflection.InfoOf.Field``2(System.Linq.Expressions.Expression{System.Func{``0,``1}})"\]</dd><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "M:CodeJam.Reflection.InfoOf.Field``2(System.Linq.Expressions.Expression{System.Func{``0,``1}})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="Overload_CodeJam_Reflection_InfoOf_Field">Field Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />