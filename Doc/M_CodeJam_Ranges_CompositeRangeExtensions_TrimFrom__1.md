# CompositeRangeExtensions.TrimFrom(*T*) Method (CompositeRange(*T*), RangeBoundaryFrom(*T*))
 

Trims the range from the left.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T> TrimFrom<T>(
	this CompositeRange<T> compositeRange,
	RangeBoundaryFrom<T> from
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function TrimFrom(Of T) ( 
	compositeRange As CompositeRange(Of T),
	from As RangeBoundaryFrom(Of T)
) As CompositeRange(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member TrimFrom : 
        compositeRange : CompositeRange<'T> * 
        from : RangeBoundaryFrom<'T> -> CompositeRange<'T> 

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CodeJam.Ranges.CompositeRange</a>(*T*)<br />The source range.</dd><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(*T*)<br />A new boundary From.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*)<br />A range trimmed with a new From boundary.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_TrimFrom">TrimFrom Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />