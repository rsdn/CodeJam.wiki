# ServiceContainer Constructor (Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> class.

**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public ServiceContainer(
	bool publishSelf = true
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional publishSelf As Boolean = true
)
```

**F#**<br />
``` F#
new : 
        ?publishSelf : bool 
(* Defaults:
        let _publishSelf = defaultArg publishSelf true
*)
-> ServiceContainer
```


#### Parameters
&nbsp;<dl><dt>publishSelf (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if set to `true` container publish itself as <a href="T_CodeJam_Services_IServicePublisher">IServicePublisher</a> service.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Services_ServiceContainer">ServiceContainer Class</a><br /><a href="Overload_CodeJam_Services_ServiceContainer__ctor">ServiceContainer Overload</a><br /><a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />