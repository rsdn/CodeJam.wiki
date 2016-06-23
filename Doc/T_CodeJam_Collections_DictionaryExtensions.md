# DictionaryExtensions Class
 

Extensions for <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Collections.DictionaryExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static class DictionaryExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class DictionaryExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type DictionaryExtensions =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_AddOrUpdate__2">AddOrUpdate(TKey, TValue)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue), Func(TKey, TValue, TValue))</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> by using the specified function if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_AddOrUpdate__2_1">AddOrUpdate(TKey, TValue)(IDictionary(TKey, TValue), TKey, TValue, Func(TKey, TValue, TValue))</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> by using the specified function if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetOrAdd__2">GetOrAdd(TKey, TValue)(IDictionary(TKey, TValue), TKey)</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetOrAdd__2_1">GetOrAdd(TKey, TValue)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue))</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetOrAdd__2_2">GetOrAdd(TKey, TValue)(IDictionary(TKey, TValue), TKey, TValue)</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2">GetValueOrDefault(TKey, TValue)(ConcurrentDictionary(TKey, TValue), TKey)</a></td><td>
Returns value associated with *key*, or default(TValue) if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_3">GetValueOrDefault(TKey, TValue)(Dictionary(TKey, TValue), TKey)</a></td><td>
Returns value associated with *key*, or default(TValue) if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_6">GetValueOrDefault(TKey, TValue)(IDictionary(TKey, TValue), TKey)</a></td><td>
Returns value associated with *key*, or default(TValue) if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_9">GetValueOrDefault(TKey, TValue)(IReadOnlyDictionary(TKey, TValue), TKey)</a></td><td>
Returns value associated with *key*, or default(TValue) if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_1">GetValueOrDefault(TKey, TValue)(ConcurrentDictionary(TKey, TValue), TKey, Func(TKey, TValue))</a></td><td>
Returns value associated with *key*, or value returned by *defaultValueFactory* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_2">GetValueOrDefault(TKey, TValue)(ConcurrentDictionary(TKey, TValue), TKey, TValue)</a></td><td>
Returns value associated with *key*, or *defaultValue* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_4">GetValueOrDefault(TKey, TValue)(Dictionary(TKey, TValue), TKey, Func(TKey, TValue))</a></td><td>
Returns value associated with *key*, or value returned by *defaultValueFactory* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_5">GetValueOrDefault(TKey, TValue)(Dictionary(TKey, TValue), TKey, TValue)</a></td><td>
Returns value associated with *key*, or *defaultValue* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_7">GetValueOrDefault(TKey, TValue)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue))</a></td><td>
Returns value associated with *key*, or value returned by *defaultValueFactory* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_8">GetValueOrDefault(TKey, TValue)(IDictionary(TKey, TValue), TKey, TValue)</a></td><td>
Returns value associated with *key*, or *defaultValue* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_10">GetValueOrDefault(TKey, TValue)(IReadOnlyDictionary(TKey, TValue), TKey, Func(TKey, TValue))</a></td><td>
Returns value associated with *key*, or value returned by *defaultValueFactory* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__2_11">GetValueOrDefault(TKey, TValue)(IReadOnlyDictionary(TKey, TValue), TKey, TValue)</a></td><td>
Returns value associated with *key*, or *defaultValue* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3">GetValueOrDefault(TKey, TValue, TResult)(ConcurrentDictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult))</a></td><td>
Returns value associated with *key*, or default value if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_3">GetValueOrDefault(TKey, TValue, TResult)(Dictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult))</a></td><td>
Returns value associated with *key*, or default value if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_6">GetValueOrDefault(TKey, TValue, TResult)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult))</a></td><td>
Returns value associated with *key*, or default value if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_9">GetValueOrDefault(TKey, TValue, TResult)(IReadOnlyDictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult))</a></td><td>
Returns value associated with *key*, or default value if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_1">GetValueOrDefault(TKey, TValue, TResult)(ConcurrentDictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult), Func(TKey, TResult))</a></td><td>
Returns value associated with *key*, or value returned by *defaultValueFactory* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_2">GetValueOrDefault(TKey, TValue, TResult)(ConcurrentDictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult), TResult)</a></td><td>
Returns value associated with *key*, or *defaultValue* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_4">GetValueOrDefault(TKey, TValue, TResult)(Dictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult), Func(TKey, TResult))</a></td><td>
Returns value associated with *key*, or value returned by *defaultValueFactory* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_5">GetValueOrDefault(TKey, TValue, TResult)(Dictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult), TResult)</a></td><td>
Returns value associated with *key*, or *defaultValue* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_7">GetValueOrDefault(TKey, TValue, TResult)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult), Func(TKey, TResult))</a></td><td>
Returns value associated with *key*, or value returned by *defaultValueFactory* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_8">GetValueOrDefault(TKey, TValue, TResult)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult), TResult)</a></td><td>
Returns value associated with *key*, or *defaultValue* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_10">GetValueOrDefault(TKey, TValue, TResult)(IReadOnlyDictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult), Func(TKey, TResult))</a></td><td>
Returns value associated with *key*, or value returned by *defaultValueFactory* if key does not exists in *dictionary*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault__3_11">GetValueOrDefault(TKey, TValue, TResult)(IReadOnlyDictionary(TKey, TValue), TKey, Func(TKey, TValue, TResult), TResult)</a></td><td>
Returns value associated with *key*, or *defaultValue* if key does not exists in *dictionary*</td></tr></table>&nbsp;
<a href="#dictionaryextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />