## The default abstractions over `System.Console` are:

```
public static void Write(object o)
public static void WriteLine(object o)
```

## To output with color there are two options:

```
public static void Write(object o, ConsoleColor color)
public static void Write(object o, Color color)
public static void WriteLine(object o, ConsoleColor color)
public static void WriteLine(object o, Color color)
```

**Color** is an `enum` from this package which specifies which color from the **defaults** to use.  
this is the recommended way to use colors because the package has 5 default colors which are used my case basis such as:

* Primary
* Secondary
* Highlight
* Success
* Error

when used like this it will make the output seem much more uniform and will be easier to code.
if you want, you can override the defaults -> like this

 ## To output while customizing parts of the same output with different colors both options support a different set of parameters

```
public static void Write(params (object item, Color color)[] elements)
public static void Write(params (object item, ConsoleColor color)[] elements)
public static void WriteLine(params (object item, Color color)[] elements)
public static void WriteLine(params (object item, ConsoleColor color)[] elements)
```

Same as the options before you have a choice between using the default or any `System.Console` color.  
here you use a `Tuple` to provide each (part, color) to the output. This is very intuitive and much more readable when inspecting the code.  

Example:

```
WriteLine(("The color ", Color.Primary), ("highlight ", Color.Highlight), ("is written in ", Color.Primary), ("this ", Color.Highlight), ("color.", Color.Primary));
```

This will write everything in `Color.Primary` and "highlight" and "this" in `Color.Highlight`.
