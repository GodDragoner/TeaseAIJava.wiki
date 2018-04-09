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

**answer::checkTimeout()**
_Returns whether the answer has timed out._