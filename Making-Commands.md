# Making a Command

To Make a Command, head over to the commands.py file. If you want to create a command, simply create and if statement that checks for "keyword" in command.

## Code Examples:

`if "hello" in command: return("Hello Sir")`

Though, if you want to have a command and you don't want Jarvis to respond, use:
<br>
`if "hello" in command: return("command no voice")`


## Voice Examples
<br>
What you want to say:
<br> 
"Hey Jarvis what time is it?"

Code:
<br>
`if "what time is it" in command: return("code to get time")`