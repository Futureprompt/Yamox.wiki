# Comments
Comments in Yamox are all multiple line. As in, there is no type of comment which ends without the end delimiter.
Comments can be placed anywhere in the code, as Yamox will ignore comments entirely.
## Delimiters
Comments in Yamox start with `:>` and end with `<:`. Anything inside the delimiters (inclusive) will be completely ignored when compiling or interpreting.
## Usage
The suggested way to write comments in Yamox is by placing it on its own line(s), like so:
``` Yamox
<code>
:> Comment here <:
<code>
```
However, Yamox comments can be placed anywhere, so the following is perfectly acceptable:
``` Yamox
<code> :> Comment here <:
<code>
```
And:
``` Yamox
<code> :> Comment here <: <code>
```