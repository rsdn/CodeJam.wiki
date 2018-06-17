# QueryableExtensions.Intersect(*T*, *TValue*) Method (IQueryable(*T*), Expression(Func(*T*, Object)), Expression(Func(*T*, Object)), Expression(Func(*T*, Boolean)), Expression(Func(*T*, Boolean)), Range(*TValue*))
 

Intersects source by specified values range.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static IQueryable<T> Intersect<T, TValue>(
	this IQueryable<T> source,
	Expression<Func<T, Object>> fromValueSelector,
	Expression<Func<T, Object>> toValueSelector,
	Expression<Func<T, bool>> fromInfinityPredicate,
	Expression<Func<T, bool>> toInfinityPredicate,
	Range<TValue> range
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Intersect(Of T, TValue) ( 
	source As IQueryable(Of T),
	fromValueSelector As Expression(Of Func(Of T, Object)),
	toValueSelector As Expression(Of Func(Of T, Object)),
	fromInfinityPredicate As Expression(Of Func(Of T, Boolean)),
	toInfinityPredicate As Expression(Of Func(Of T, Boolean)),
	range As Range(Of TValue)
) As IQueryable(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Intersect : 
        source : IQueryable<'T> * 
        fromValueSelector : Expression<Func<'T, Object>> * 
        toValueSelector : Expression<Func<'T, Object>> * 
        fromInfinityPredicate : Expression<Func<'T, bool>> * 
        toInfinityPredicate : Expression<Func<'T, bool>> * 
        range : Range<'TValue> -> IQueryable<'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">System.Linq.IQueryable</a>(*T*)<br />The source.</dd><dt>fromValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>))<br />From value selector.</dd><dt>toValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>))<br />To value selector.</dd><dt>fromInfinityPredicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>))<br />From infinity predicate.</dd><dt>toInfinityPredicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>))<br />To infinity predicate.</dd><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(*TValue*)<br />The range.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /><dt>TValue</dt><dd>The type of the value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*T*)<br />Intersection

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_QueryableExtensions">QueryableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_QueryableExtensions_Intersect">Intersect Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />