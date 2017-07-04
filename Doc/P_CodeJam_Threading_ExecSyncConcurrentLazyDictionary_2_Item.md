# ExecSyncConcurrentLazyDictionary(*TKey*, *TValue*).Item Property 
 

Gets the element that has the specified key in the read-only dictionary.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public TValue this[
	TKey key
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	key As TKey
) As TValue
	Get
```

**F#**<br />
``` F#
abstract Item : 'TValue with get
override Item : 'TValue with get
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">*TKey*</a><br />The key to locate.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">*TValue*</a><br />The element that has the specified key in the read-only dictionary.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/hh136396" target="_blank">IReadOnlyDictionary(TKey, TValue).Item(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*key* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/9a35cy81" target="_blank">KeyNotFoundException</a></td><td>The property is retrieved and *key* is not found.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">ExecSyncConcurrentLazyDictionary(TKey, TValue) Class</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />