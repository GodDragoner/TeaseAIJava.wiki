### What is an answer object?

An answer object is used to store and represent the latest message that the sub sent. It is returned by the sendInput(...) chat method.

### How do I use it properly?
The answer object provides multiple methods to check whether the answer is fitting what you are looking for.
These are the methods:

**answer::matchesRegex(String... regexes)**
_Returns whether one of the provided regexes is matching the answer string_

**answer::matchesRegexLowerCase(String... regexes)**
_Returns whether one of the provided regexes is matching the lower case answer string. Useful if you want to ignore the case without implementing it into your regex pattern._

**answer::contains(String... regexes)**
_Returns whether the answer contains one of the provided strings._

**answer::isLike(String... regexes)**
_Returns whether the answer contains one of the provided strings ignoring the case._

**answer::isTimeout()**
_Returns whether the answer has timed out._

**answer::loop()**
_Loops the answer if you want to wait for a new message from the sub._

### Okay, I get it but still I want an example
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
With timeout:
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