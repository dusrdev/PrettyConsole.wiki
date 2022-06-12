## Default abstractions

```
public static T ReadLine<T>(ReadOnlySpan<char> message)
```

To use this is much easier than the default from `System.Console`, all you need is to specify the type of input and provide a message (there will be a single space between the message and input by default). and the method will convert to your desired type by itself and also throw an appropriate exception if it should occur.

Example:

```
int num = ReadLine<int>("Enter number:");
```

## Request any input

```
public static void RequestAnyInput(string message = "Press any key to continue")
```

this is similar to how you would use `ReadKey()` from `System.Console`. it will show the message and wait for the user to break by pressing **Enter**.

## Confirm

```
public static bool Confirm(ReadOnlySpan<char> message)
```

This is used to confirm a boolean choice from the user, such as "Save output"... it will handle the input with the message.  
inputs such as "y", "yes" or line break (pressing Enter) will be parsed as `true`.  
all the rest will be regarded as `false`.  

* This input method ignores case.