# CompositeRange(*T*, *TKey*).IsMerged Property 
 

The composite range cannot be simplified anymore. Subranges do not intersect and start one exactly after another.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public bool IsMerged { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsMerged As Boolean
	Get
```

**F#**<br />
``` F#
member IsMerged : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if all subranges are merged already; otherwise, `false`.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />