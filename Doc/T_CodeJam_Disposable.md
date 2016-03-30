# Disposable Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Helper methods for <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Disposable<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class Disposable
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PublicAPIAttribute>
Public NotInheritable Class Disposable
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
[<PublicAPIAttribute>]
type Disposable =  class end
```

The Disposable type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Disposable_Create">Create</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instanse that calls *disposeAction* on disposing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Disposable_Merge">Merge(IEnumerable(IDisposable))</a></td><td>
Combine multiple <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instances into single one.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Disposable_Merge_1">Merge(IDisposable[])</a></td><td>
Combine multiple <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instances into single one.</td></tr></table>&nbsp;
<a href="#disposable-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Disposable_Empty">Empty</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instance without any code in <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a>.</td></tr></table>&nbsp;
<a href="#disposable-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />