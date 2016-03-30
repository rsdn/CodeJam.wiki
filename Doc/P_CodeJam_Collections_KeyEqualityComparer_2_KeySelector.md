# KeyEqualityComparer(*T*, *TKey*).KeySelector Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the function to extract the key for each element.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
public Func<T, TKey> KeySelector { get; }
```

**VB**<br />
``` VB
<NotNullAttribute>
Public ReadOnly Property KeySelector As Func(Of T, TKey)
	Get
```

**F#**<br />
``` F#
[<NotNullAttribute>]
member KeySelector : Func<'T, 'TKey> with get

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Collections_KeyEqualityComparer_2">*T*</a>, <a href="T_CodeJam_Collections_KeyEqualityComparer_2">*TKey*</a>)<br />The function to extract the key for each element.

## See Also


#### Reference
<a href="T_CodeJam_Collections_KeyEqualityComparer_2">KeyEqualityComparer(T, TKey) Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />