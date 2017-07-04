# RangeBoundaryFrom(*T*).GreaterThanOrEqual Operator (RangeBoundaryFrom(*T*), RangeBoundaryFrom(*T*))
 

Implements the operator >=.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool operator >=(
	RangeBoundaryFrom<T> boundary1,
	RangeBoundaryFrom<T> boundary2
)
```

**VB**<br />
``` VB
Public Shared Operator >= ( 
	boundary1 As RangeBoundaryFrom(Of T),
	boundary2 As RangeBoundaryFrom(Of T)
) As Boolean
```

**F#**<br />
``` F#
static let inline (>=)
        boundary1 : RangeBoundaryFrom<'T> * 
        boundary2 : RangeBoundaryFrom<'T>  : bool
```


#### Parameters
&nbsp;<dl><dt>boundary1</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a>)<br />The boundary1.</dd><dt>boundary2</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a>)<br />The boundary2.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`True`, if boundary1 >= boundary2.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_RangeBoundaryFrom_1_op_GreaterThanOrEqual">GreaterThanOrEqual Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />