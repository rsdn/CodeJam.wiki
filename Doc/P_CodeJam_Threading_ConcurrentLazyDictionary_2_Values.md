# ConcurrentLazyDictionary(*TKey*, *TValue*).Values Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets an enumerable collection that contains the values in the read-only dictionary.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<TValue> Values { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Values As IEnumerable(Of TValue)
	Get
```

**F#**<br />
``` F#
abstract Values : IEnumerable<'TValue> with get
override Values : IEnumerable<'TValue> with get
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_Threading_ConcurrentLazyDictionary_2">*TValue*</a>)<br />An enumerable collection that contains the values in the read-only dictionary.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/hh192237" target="_blank">IReadOnlyDictionary(TKey, TValue).Values</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Threading_ConcurrentLazyDictionary_2">ConcurrentLazyDictionary(TKey, TValue) Class</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />