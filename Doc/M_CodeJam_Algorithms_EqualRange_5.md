# Algorithms.EqualRange Method (IList(DateTimeOffset), DateTimeOffset, Int32, Int32)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the tuple of [i, j] where i is the smallest index in the range [startIndex, endIndex - 1] such that list[i] >= value or endIndex if no such i exists j is the smallest index in the range [startIndex, endIndex - 1] such that list[i] > value or endIndex if no such j exists

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ValueTuple<int, int> EqualRange(
	this IList<DateTimeOffset> list,
	DateTimeOffset value,
	int startIndex,
	int endIndex
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EqualRange ( 
	list As IList(Of DateTimeOffset),
	value As DateTimeOffset,
	startIndex As Integer,
	endIndex As Integer
) As ValueTuple(Of Integer, Integer)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EqualRange : 
        list : IList<DateTimeOffset> * 
        value : DateTimeOffset * 
        startIndex : int * 
        endIndex : int -> ValueTuple<int, int> 

```


#### Parameters
&nbsp;<dl><dt>list</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>)<br />The sorted list</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />The value to compare</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The minimum index</dd><dt>endIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The upper bound for the index (not included)</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_ValueTuple_2">ValueTuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The tuple of lower bound and upper bound for the value

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Algorithms">Algorithms Class</a><br /><a href="Overload_CodeJam_Algorithms_EqualRange">EqualRange Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />