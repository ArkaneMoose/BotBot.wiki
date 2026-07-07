This page gives examples of working "source code" of bots made from Botbot.

## ExampleBot
    !createbot &test @ExampleBot
    (+init) -> Hi I am a bot;  
    ^!randomnumber$ -> [1,2,3,4,5,6,7,8,9,0];
    ^!set\s+(\w+)\s+(.+)$ -> !var \1 = \2;
    ^!get\s+(\w+)$ -> ${variables.get(groups[1])}
- `!createbot &test @ExampleBot` Makes the bot in the room [test](https://euphoria.leet.nu/room/test), and gives it the name ExampleBot.
- `(+init)` is a special trigger run once on bot creation, which makes the bot say "Hi I am a bot" in the test room. _Note the semicolon `;` which separates statements._
- `^!randomnumber$` The caret `^` specifies that the message that will trigger the reply has to start with "!randomnumber". The dollar sign `$` means the message has to end with "!randomnumber". Thus the only message that triggers this response is "!randomnumber". `[1,2,3,4,5,6,7,8,9,0]`) Is for responding from choosing randomly one of the numbers to output. *[Hi,,,,] means that there is a 20% chance "Hi" is the response and 80% that there is no response*
- `!set NAME VALUE` The set command matches a single word followed by anything, and creates variable NAME which stores the VALUE. `\1` and `\2` are backreferences which insert the contents of the capturing groups in the regex. `\1` inserts the contents of `(\w+)` which matches a single word, and `\2` inserts the contents of `(.+)` which matches one or more characters. `\s+` matches one or more whitespace characters (spaces, newlines, tabs, etc). For example "!set hi hello there" would store the string "hello there" in the variable "hi".
- `!get NAME` The get command matches a single word, retrieves the value of a variable NAME by retrieving it from the variables dict. The text inside of `${...}` is a Python expression which is run in a sandbox. Inside the Python sandbox `\1` doesn't work, so we use `groups[1]` instead to retrieve the contents of the capturing group `(\w+)`. So "!get hi" would reply "hello". Note that if the variable doesn't exist an error message will be returned instead. To avoid an error, a default could be passed instead: `${variables.get(groups[1], "default value")}`

---
