# ReaderWriterLockSlimExtensions Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents the extenion methods for <a href="http://msdn2.microsoft.com/en-us/library/bb300132" target="_blank">ReaderWriterLockSlim</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Threading.ReaderWriterLockSlimExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class ReaderWriterLockSlimExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PublicAPIAttribute>
Public NotInheritable Class ReaderWriterLockSlimExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
[<PublicAPIAttribute>]
type ReaderWriterLockSlimExtensions =  class end
```

The ReaderWriterLockSlimExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ReaderWriterLockSlimExtensions_GetReadLock">GetReadLock</a></td><td>
Tries to enter the lock in read mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ReaderWriterLockSlimExtensions_GetUpgradeableReadLock">GetUpgradeableReadLock</a></td><td>
Tries to enter the lock in upgradeable mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_ReaderWriterLockSlimExtensions_GetWriteLock">GetWriteLock</a></td><td>
Tries to enter the lock in write mode.</td></tr></table>&nbsp;
<a href="#readerwriterlockslimextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />