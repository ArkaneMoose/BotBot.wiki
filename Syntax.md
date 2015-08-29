All BotBot code should follow this format. 

There should be a regex followed by a `->` followed by a response for when a message matches that regex. For example,  
`^hi$ -> Hello, there.`

(What's a regex? Think of it as pattern matching on steroids. Check out a tutorial and reference [here](http://www.regular-expressions.info/).)

To have multiple regex-reply lines, then simply separate each one with a semicolon.  
`^hi$ -> Hi.; ^hello$ -> Hello.`

# Responses
A response can be formatted in one of three ways:
- `Normal Response`
- `[List, of, responses, from, which, to, randomly, choose]`
- `{Multiple, responses, to, a, single, message}`

These response methods can also be nested like so (will send either a or b and c):  
`[a, {b, c}]`

Arguments can even be left out. Simply use an empty string as the response, and no message will be displayed. This can be useful in lists; for example, `[Lorem ipsum,,,]` would display "Lorem ipsum" in response to the trigger only 1/4 of the time.

# Specials
You can use `(sender)` in the response to include the name of the sender of the message that you are replying to.
If you use `(@sender)` the name of the sender will have an "@" in front.
