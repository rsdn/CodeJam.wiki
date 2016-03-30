# KeyEqualityComparer(*T*, *TKey*).Comparer Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the equality comparer to use to compare the keys.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
public IEqualityComparer<TKey> Comparer { get; }
```

**VB**<br />
``` VB
<NotNullAttribute>
Public ReadOnly Property Comparer As IEqualityComparer(Of TKey)
	Get
```

**F#**<br />
``` F#
[<NotNullAttribute>]
member Comparer : IEqualityComparer<'TKey> with get

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a>(<a href="T_CodeJam_Collections_KeyEqualityComparer_2">*TKey*</a>)<br />The equality comparer to use to compare the keys.

## See Also


#### Reference
<a href="T_CodeJam_Collections_KeyEqualityComparer_2">KeyEqualityComparer(T, TKey) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />