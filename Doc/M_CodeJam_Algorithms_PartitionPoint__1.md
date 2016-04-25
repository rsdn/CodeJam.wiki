# Algorithms.PartitionPoint(*T*) Method (IList(*T*), Int32, Int32, Predicate(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the index i in the range [startIndex, endIndex - 1] such that predicate(list[j]) = true for j < i and predicate(list[k]) = false for k >= i or endIndex if no such i exists 

## Remarks
The list should be partitioned according to the predicate

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static int PartitionPoint<T>(
	this IList<T> list,
	int startIndex,
	int endIndex,
	Predicate<T> predicate
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function PartitionPoint(Of T) ( 
	list As IList(Of T),
	startIndex As Integer,
	endIndex As Integer,
	predicate As Predicate(Of T)
) As Integer
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member PartitionPoint : 
        list : IList<'T> * 
        startIndex : int * 
        endIndex : int * 
        predicate : Predicate<'T> -> int 

```


#### Parameters
&nbsp;<dl><dt>list</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(*T*)<br />The sorted list</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The minimum index</dd><dt>endIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The upper bound for the index (not included)</dd><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(*T*)<br />The predicate</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The list element type</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The partition point

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Algorithms">Algorithms Class</a><br /><a href="Overload_CodeJam_Algorithms_PartitionPoint">PartitionPoint Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />