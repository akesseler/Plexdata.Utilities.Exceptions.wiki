# ThrowIfNullOrEmptyExtension Class
 

Provides extension methods for null and empty checks of values of type `String`.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Plexdata.Utilities.Exceptions.Extensions.ThrowIfNullOrEmptyExtension<br />
**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.2+f6f510c5e3b98d1ebaf5a18f1b89b56e0a091dd9

## Syntax

**C#**<br />
``` C#
public static class ThrowIfNullOrEmptyExtension
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="94ee3f9a-cba3-7608-699e-b0befd2f785f">ThrowIfNullOrEmpty(String, String, String)</a></td><td>
Throws if *value* is null or empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="ac73fe26-115f-60d0-f489-ea24cbabe647">ThrowIfNullOrEmpty(TException)(String, String, String)</a></td><td>
Throws if *value* is null or empty.</td></tr></table>&nbsp;
<a href="#throwifnulloremptyextension-class">Back to Top</a>

## Remarks
This class provides extension methods for null and empty checks of values of type `String`.

## Examples

This example throws an exception of type `ArgumentOutOfRangeException` with default message, if parameter `name` is null or empty.

```
public void Process(String name)
{
    name.ThrowIfNullOrEmpty();
}
```

This example throws an exception of type `ArgumentException` with default message, if parameter `name` is null or empty.

```
public void Process(String name)
{
    name.ThrowIfNullOrEmpty<ArgumentException>();
}
```


## See Also


#### Reference
<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br />