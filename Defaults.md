## 1. Colors

the package uses 6 default colors to create a uniform output and input, these colors are:

* Primary - (Default = `System.ConsoleColor.White`)
* Secondary - (Default = `System.ConsoleColor.Gray`)
* Highlight - (Default = `System.ConsoleColor.Blue`)
* Success - (Default = `System.ConsoleColor.Green`)
* Error - (Default = `System.ConsoleColor.Red`)
* Input - (Default = `System.ConsoleColor.Gray`)

these can be used when inside outputs by using the `Color` enum.  

## Overriding the default colors

you can override the default colors by calling the method `SetColors(Action<Colors> modification)`  
you can use this to override all default colors or just the ones you choose.  

Example:

```
SetColors(colors => {
                colors.Input = ConsoleColor.Magenta;
                colors.Highlight = ConsoleColor.Cyan;
            });
```

this will set the input color to Magenta and highlight color to Cyan.  

if you want to reset the colors somewhere along the way, you can do so by calling `ResetDefaultColors()`.