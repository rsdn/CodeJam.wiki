# CompositeRangeExtensions.Union(*T*) Method (CompositeRange(*T*), CompositeRange(*T*))
 

Returns a union range containing all subranges.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T> Union<T>(
	this CompositeRange<T> compositeRange,
	CompositeRange<T> other
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Union(Of T) ( 
	compositeRange As CompositeRange(Of T),
	other As CompositeRange(Of T)
) As CompositeRange(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Union : 
        compositeRange : CompositeRange<'T> * 
        other : CompositeRange<'T> -> CompositeRange<'T> 

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CodeJam.Ranges.CompositeRange</a>(*T*)<br />The source range.</dd><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CodeJam.Ranges.CompositeRange</a>(*T*)<br />The range to union with.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*)<br />A union range containing all subranges.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_Union">Union Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />