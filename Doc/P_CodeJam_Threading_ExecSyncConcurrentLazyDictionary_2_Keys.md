# ExecSyncConcurrentLazyDictionary(*TKey*, *TValue*).Keys Property 
 

Gets an enumerable collection that contains the keys in the read-only dictionary.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<TKey> Keys { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Keys As IEnumerable(Of TKey)
	Get
```

**F#**<br />
``` F#
abstract Keys : IEnumerable<'TKey> with get
override Keys : IEnumerable<'TKey> with get
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">*TKey*</a>)<br />An enumerable collection that contains the keys in the read-only dictionary.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/hh192240" target="_blank">IReadOnlyDictionary(TKey, TValue).Keys</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">ExecSyncConcurrentLazyDictionary(TKey, TValue) Class</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />