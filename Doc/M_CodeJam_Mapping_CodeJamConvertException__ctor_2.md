# CodeJamConvertException Constructor (SerializationInfo, StreamingContext)
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the <a href="T_CodeJam_Mapping_CodeJamConvertException">CodeJamConvertException</a> class with serialized data.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
protected CodeJamConvertException(
	SerializationInfo info,
	StreamingContext context
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	info As SerializationInfo,
	context As StreamingContext
)
```

**F#**<br />
``` F#
new : 
        info : SerializationInfo * 
        context : StreamingContext -> CodeJamConvertException
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">System.Runtime.Serialization.SerializationInfo</a><br />The object that holds the serialized object data.</dd><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">System.Runtime.Serialization.StreamingContext</a><br />The contextual information about the source or destination.</dd></dl>

## Remarks
This constructor is called during deserialization to reconstitute the exception object transmitted over a stream.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_CodeJamConvertException">CodeJamConvertException Class</a><br /><a href="Overload_CodeJam_Mapping_CodeJamConvertException__ctor">CodeJamConvertException Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />