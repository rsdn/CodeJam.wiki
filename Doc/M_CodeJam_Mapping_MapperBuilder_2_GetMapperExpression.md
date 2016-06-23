# MapperBuilder(*TFrom*, *TTo*).GetMapperExpression Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a mapper expression to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Expression<Func<TFrom, TTo, IDictionary<Object, Object>, TTo>> GetMapperExpression()
```

**VB**<br />
``` VB
Public Function GetMapperExpression As Expression(Of Func(Of TFrom, TTo, IDictionary(Of Object, Object), TTo))
```

**F#**<br />
``` F#
member GetMapperExpression : unit -> Expression<Func<'TFrom, 'TTo, IDictionary<Object, Object>, 'TTo>> 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549430" target="_blank">Func</a>(<a href="T_CodeJam_Mapping_MapperBuilder_2">*TFrom*</a>, <a href="T_CodeJam_Mapping_MapperBuilder_2">*TTo*</a>, <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>), <a href="T_CodeJam_Mapping_MapperBuilder_2">*TTo*</a>))<br />Mapping expression.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MapperBuilder_2">MapperBuilder(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />