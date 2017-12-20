# Printing
Printing text in Yamox is intended to be easy, but also flexible.
## Syntax
``` Yamox
o <string>/(<string>, col = <bool>, end = <string>);
```
## Usage
In Yamox, the print function is `o`, which is for "output". While printing isn't the only form of output Yamox can do, it is the primary type.
If all that is needed to be printed is a simple string, `o` can be used without brackets, like so:
``` Yamox
o "Hello World!";
```
This is also true for basic string formatting using `%`. For example:
``` Yamox
Name = "John";
o "Hello there, %s" % Name;
```
And also for concatenation:
``` Yamox
o "Hello " & "World!";
```
**Note:** By default, the line printed will not create a newline at the end. Use `\n` for this.

## Advanced Usage
The printing function in Yamox can also do other things, such as color. In order to do this, Yamox needs to know that you wish to use color. It will try to use color, but if it can't (possibly an issue with the terminal), it will print in the normal terminal color.

The simplest way to print in color is by using `#` in your string, followed by the 6-digit hexadecimal number that corresponds to the desired color. Like so:
``` Yamox
o ("#FFFFFFI'm in white! #FF0000I'm in red! #A7B3F1I don't know what I am!", col = bt);
```
**Note: **`bt` is the boolean true, `bf` is the boolean false.