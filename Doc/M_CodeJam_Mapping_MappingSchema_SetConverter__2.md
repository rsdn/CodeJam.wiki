# MappingSchema.SetConverter(*TFrom*, *TTo*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds a function expression that converts a value of type <i>fromType</i> to <i>toType</i>.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void SetConverter<TFrom, TTo>(
	Func<TFrom, TTo> func
)

```

**VB**<br />
``` VB
Public Sub SetConverter(Of TFrom, TTo) ( 
	func As Func(Of TFrom, TTo)
)
```

**F#**<br />
``` F#
member SetConverter : 
        func : Func<'TFrom, 'TTo> -> unit 

```


#### Parameters
&nbsp;<dl><dt>func</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TFrom*, *TTo*)<br />Convert function.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd>Type to convert from.</dd><dt>TTo</dt><dd>Type to convert to.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />