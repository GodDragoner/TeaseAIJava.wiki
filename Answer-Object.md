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

**answer::isInteger()/isInt()**
_Returns whether the answer is an integer_

**answer::getInteger()/getInt()**
_Returns the integer object represented by the answer. Never use without checking isInteger first_

**answer::isDouble()**
_Returns whether the answer is a double_

**answer::getDouble()**
_Returns the double object represented by the answer. Never use without checking isDouble first_

**answer::getAnswer()**
_Returns the answer the user gave as a string_

**answer::addOption(String optionMessage)**
_Adds an option to the lazy sub interface that sends the message provided when clicked_

**answer::addOption(String optionName, String optionMessage)**
_Adds an option to the lazy sub interface and sends the message provided when clicked_

**answer::clearOptions()**
_Clears all non default options from the lazy sub interface, always use when done with an answer unless you want those options to remain available_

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

Accept custom integer input:
```
    sendMessage("Which personality do you choose...");
    answer = sendInput("1, 2 or 3?");

    while (true) {
        if (answer.isInteger()) {
            const id = answer.getInt();
            if (id > 3) {
                sendMessage("You can't choose a number higher than 3. 1, 2 or 3?");
                answer.loop();
            } else {
                setVar("personalityStrictness", id - 1);
                break;
            }
        } else {
            sendMessage("1, 2 or 3?");
            answer.loop();
        }
    }
```

Accept custom string input (simplified - just use getAnswer in general if you want to get the full string the user replied):
```
sendMessage("So tell me the full name of the first person", false);
setVar('blackmailName1', createInput().getAnswer());
sendMessage("Good, and now their phone number...", false);
setVar('blackmailPhone1', createInput().getAnswer());
```