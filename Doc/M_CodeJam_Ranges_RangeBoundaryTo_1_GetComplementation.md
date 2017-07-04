# RangeBoundaryTo(*T*).GetComplementation Method 
 

Returns complementation for the boundary. The conversions are: * 'a]' -> '(a' * '[a' -> 'a)' * 'a)' -> '[a' * '(a' -> 'a]' Empty or infinite boundaries will throw. Check the <a href="P_CodeJam_Ranges_RangeBoundaryTo_1_HasValue">HasValue</a> before calling the method.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public RangeBoundaryFrom<T> GetComplementation()
```

**VB**<br />
``` VB
Public Function GetComplementation As RangeBoundaryFrom(Of T)
```

**F#**<br />
``` F#
member GetComplementation : unit -> RangeBoundaryFrom<'T> 

```


#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_RangeBoundaryTo_1">*T*</a>)<br />Complementation for the boundary.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryTo_1">RangeBoundaryTo(T) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />