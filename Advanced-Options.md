## Selection

```
public static string Selection(ReadOnlySpan<char> title, IEnumerable<string> choices)
```

This option is used when you give a user a list of options and want him to select one.  
the `choices` will be displayed as an enumerated list, the user will select the option by number, and the choice in string will be returned.  

Example:

```
string choice = Selection("Select the desired option:", new string[] { "one", "two", "three" });
```

Will display:

```
Select the desired option:

1. one
2. two
3. three
```

if the user selects `2`, than `choice == "two"`.

## Multi-selection

```
public static List<string> MultiSelection(ReadOnlySpan<char> title, IEnumerable<string> choices)
```

Multi-selection is similar to selection except it will allow the user to select multiple options by entering their corresponding numbers separated by spaces.  

* The order in which they are entered does not matter.

If the choices are the same as previous example, and the user enters `"1 3"` or `"3 1"`, than a list containing `{ "one", "three" }` will be returned.

## Tree menu

```
public static (string option, string subOption) TreeMenu(ReadOnlySpan<char> title, Dictionary<string, List<string>> menu)
```

This is a more complex option and should be used when dealing with nested options.  
you will need to create a dictionary in which every key is the option name, and a list of nested choices is it's value.  
the user will interact with this menu in a same matter as the previous options, by entered the number of option and number of sub option like this: "1 3"  
this will return the string of the main option, and string of the nested option.