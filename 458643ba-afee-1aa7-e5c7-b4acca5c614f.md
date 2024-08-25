# ThrowIfNotVerifiedExtension Class
 

Provides extension methods for verification of values of any type.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Plexdata.Utilities.Exceptions.Extensions.ThrowIfNotVerifiedExtension<br />
**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.2+f6f510c5e3b98d1ebaf5a18f1b89b56e0a091dd9

## Syntax

**C#**<br />
``` C#
public static class ThrowIfNotVerifiedExtension
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="0a3ba963-0c26-7ded-a2f5-55bcc899a1b7">ThrowIfNotVerified(TValue)(TValue, Func(Boolean), String, String)</a></td><td>
Throws if *value* is null or if the delegate *verifier* returns false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="a68f1d87-f832-0e4c-22c6-76ff14ede18c">ThrowIfNotVerified(TValue)(TValue, Func(TValue, Boolean), String, String)</a></td><td>
Throws if *value* is null or if the delegate *verifier* returns false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="0107bd4f-0ed5-6bf2-fb11-766c8e073dad">ThrowIfNotVerified(TValue, TException)(TValue, Func(Boolean), String, String)</a></td><td>
Throws if *value* is null or if the delegate *verifier* returns false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="410bb63e-0270-c29f-b5a6-c77939795a6b">ThrowIfNotVerified(TValue, TException)(TValue, Func(TValue, Boolean), String, String)</a></td><td>
Throws if *value* is null or if the delegate *verifier* returns false.</td></tr></table>&nbsp;
<a href="#throwifnotverifiedextension-class">Back to Top</a>

## Remarks
This class provides extension methods for verification of values of any type. A delegate is used to performs the actual verification action. This delegate returns a `Boolean` as a result.

## Examples

Consider the example class `Data` that is able to verify itself by implementing a parameterless method `IsValid()`. This method is used as delegate in the call of the extension method `ThrowIfNotVerified()`.

```
public class Data { public Boolean IsValid() { return true; } }
```

This example throws an exception of type <a href="5e7f3fcc-bcfc-a3b7-4fc1-5513509e35b8">ArgumentVerifyException</a> with default message, if parameter `data` is null or not verified.

```
public void Process(Data data)
{
    data.ThrowIfNotVerified(() => data.IsValid());
}
```

Alternatively, it is also possible to implement such a verification functionality as an independent method as shown here.

```
private Boolean Verify(Data data)
{
    return true;
}

public void Process(Data data)
{
    data.ThrowIfNotVerified(() => this.Verify(data));
}
```


## See Also


#### Reference
<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br />