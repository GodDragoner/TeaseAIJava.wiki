## Misc

### sleep(int seconds)
Sleeps the thread for the given duration (basically waits for the given amount of time before continuing with the code).

**Parameters:**
_seconds_ - The amount of seconds you want to wait before continuing with the following code

**Example:**
```
    sendMessage("Rest before you start again");
    sleep(randomInteger(10, 25));
```

***

### wait(int seconds)
Wait for the given duration (basically waits for the given amount of time before continuing with the code). However this allows the thread to be notified internally to continue (for example when a sub sends a message). Only use this when you know what you are doing.

**Parameters:**
_seconds_ - The amount of seconds you want to wait before continuing with the following code

**Example:**
```
    sendMessage("Rest before you start again");
    wait(randomInteger(10, 25));
```

***