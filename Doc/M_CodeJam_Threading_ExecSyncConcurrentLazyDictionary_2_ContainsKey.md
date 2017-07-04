# ExecSyncConcurrentLazyDictionary(*TKey*, *TValue*).ContainsKey Method 
 

Determines whether the read-only dictionary contains an element that has the specified key.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public bool ContainsKey(
	TKey key
)
```

**VB**<br />
``` VB
Public Function ContainsKey ( 
	key As TKey
) As Boolean
```

**F#**<br />
``` F#
abstract ContainsKey : 
        key : 'TKey -> bool 
override ContainsKey : 
        key : 'TKey -> bool 
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">*TKey*</a><br />The key to locate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the read-only dictionary contains an element that has the specified key; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/hh136572" target="_blank">IReadOnlyDictionary(TKey, TValue).ContainsKey(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*key* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">ExecSyncConcurrentLazyDictionary(TKey, TValue) Class</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />