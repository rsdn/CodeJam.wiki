# ExecSyncConcurrentLazyDictionary(*TKey*, *TValue*).TryGetValue Method 
 

Gets the value that is associated with the specified key.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public bool TryGetValue(
	TKey key,
	out TValue value
)
```

**VB**<br />
``` VB
Public Function TryGetValue ( 
	key As TKey,
	<OutAttribute> ByRef value As TValue
) As Boolean
```

**F#**<br />
``` F#
abstract TryGetValue : 
        key : 'TKey * 
        value : 'TValue byref -> bool 
override TryGetValue : 
        key : 'TKey * 
        value : 'TValue byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">*TKey*</a><br />The key to locate.</dd><dt>value</dt><dd>Type: <a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">*TValue*</a><br />When this method returns, the value associated with the specified key, if the key is found; otherwise, the default value for the type of the *value* parameter. This parameter is passed uninitialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the object that implements the <a href="http://msdn2.microsoft.com/en-us/library/hh136548" target="_blank">IReadOnlyDictionary(TKey, TValue)</a> interface contains an element that has the specified key; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/hh192400" target="_blank">IReadOnlyDictionary(TKey, TValue).TryGetValue(TKey, TValue)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*key* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Threading_ExecSyncConcurrentLazyDictionary_2">ExecSyncConcurrentLazyDictionary(TKey, TValue) Class</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />