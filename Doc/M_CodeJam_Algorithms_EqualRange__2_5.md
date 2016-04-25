# Algorithms.EqualRange(*TElement*, *TValue*) Method (IList(*TElement*), *TValue*, Int32, Int32, Func(*TElement*, *TValue*, Int32))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the tuple of [i, j] where i is the smallest index in the range [startIndex, endIndex - 1] such that list[i] >= value or endIndex if no such i exists j is the smallest index in the range [startIndex, endIndex - 1] such that list[i] > value or endIndex if no such j exists

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ValueTuple<int, int> EqualRange<TElement, TValue>(
	this IList<TElement> list,
	TValue value,
	int startIndex,
	int endIndex,
	Func<TElement, TValue, int> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EqualRange(Of TElement, TValue) ( 
	list As IList(Of TElement),
	value As TValue,
	startIndex As Integer,
	endIndex As Integer,
	comparer As Func(Of TElement, TValue, Integer)
) As ValueTuple(Of Integer, Integer)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EqualRange : 
        list : IList<'TElement> * 
        value : 'TValue * 
        startIndex : int * 
        endIndex : int * 
        comparer : Func<'TElement, 'TValue, int> -> ValueTuple<int, int> 

```


#### Parameters
&nbsp;<dl><dt>list</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(*TElement*)<br />The sorted list</dd><dt>value</dt><dd>Type: *TValue*<br />The value to compare</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The minimum index</dd><dt>endIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The upper bound for the index (not included)</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*TElement*, *TValue*, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The function with the Comparer<T>.Compare semantics</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TElement</dt><dd>The list element type</dd><dt>TValue</dt><dd>The type of the value</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_ValueTuple_2">ValueTuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The tuple of lower bound and upper bound for the value

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(*TElement*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Algorithms">Algorithms Class</a><br /><a href="Overload_CodeJam_Algorithms_EqualRange">EqualRange Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />