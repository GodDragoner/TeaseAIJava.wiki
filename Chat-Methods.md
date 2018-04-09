### sendMessage(String message)
Sends a message to the chat using the current selected sender.

**Parameters:**

_message_ - The message to send

**Example:**

`sendMessage("Greetings %name%");`

***

### sendMessage(String message, int secondsToWaitAfterwards)
Sends a message to the chat using the current selected sender and waits for x seconds after sending the message before continuing.

**Parameters:**

_message_ - The message to send
_secondsToWaitAfterwards_ - The amount of seconds to wait after the message was send

**Example:**

`sendMessage("Greetings %name%", 10);`

***

### sendInput(String message)
Sends a message to the chat using the current selected sender and returns an [answer](https://github.com/GodDragoner/TeaseAIJava/wiki/Answer-Object) object and afterwards waits for a message from the sub.

**Parameters:**

_message_ - The message to send

**Example:**

```
answer = sendInput("Hey %name%");
while (true) {
    if (answer.matchesRegexLowerCase("hey([ ]|$)", "hello([ ]|$)", "hi([ ]|$)")) {
        break;
    } else {
        sendMessage("What did you say?");
        answer.loop();
    }
}
sendMessage("You greeted me!");
```

***

### sendInput(String message, int secondsTillTimeout)
Sends a message to the chat using the current selected sender and returns an [answer](https://github.com/GodDragoner/TeaseAIJava/wiki/Answer-Object) object and afterwards waits for a message from the sub for a max of x seconds.

**Parameters:**

_message_ - The message to send

_secondsTillTimeout_ - The duration in seconds to wait before the answer should timeout

**Example:**

```
answer = sendInput("Hey %name%", 10);
while (true) {
    if (answer.matchesRegexLowerCase("hey([ ]|$)", "hello([ ]|$)", "hi([ ]|$)")) {
        sendMessage("You greeted me!");
        break;
    } else if(answer.isTimeout()) {
        sendMessage("You failed to greet me properly within 10 seconds.");
        //Punish
    } else {
        sendMessage("What did you say?");
        answer.loop();
   }
}
sendMessage("Okay, let's move on");
```