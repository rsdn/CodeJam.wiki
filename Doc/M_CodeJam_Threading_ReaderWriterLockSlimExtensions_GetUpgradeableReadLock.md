# ReaderWriterLockSlimExtensions.GetUpgradeableReadLock Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Tries to enter the lock in upgradeable mode.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static ReaderWriterLockSlimExtensions.UpgradeableReadLockScope GetUpgradeableReadLock(
	[NotNullAttribute] this ReaderWriterLockSlim readerWriterLock
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function GetUpgradeableReadLock ( 
	<NotNullAttribute> readerWriterLock As ReaderWriterLockSlim
) As ReaderWriterLockSlimExtensions.UpgradeableReadLockScope
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member GetUpgradeableReadLock : 
        [<NotNullAttribute>] readerWriterLock : ReaderWriterLockSlim -> ReaderWriterLockSlimExtensions.UpgradeableReadLockScope 

```


#### Parameters
&nbsp;<dl><dt>readerWriterLock</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb300132" target="_blank">System.Threading.ReaderWriterLockSlim</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/bb300132" target="_blank">ReaderWriterLockSlim</a> instance.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Threading_ReaderWriterLockSlimExtensions_UpgradeableReadLockScope">ReaderWriterLockSlimExtensions.UpgradeableReadLockScope</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> object that reduce the recursion count for upgradeable mode, and exits upgradeable mode if the resulting count is 0 (zero).

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb300132" target="_blank">ReaderWriterLockSlim</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Threading_ReaderWriterLockSlimExtensions">ReaderWriterLockSlimExtensions Class</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />