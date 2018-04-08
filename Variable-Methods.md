## Variables

### getVar(String variableName)
Gets the value of a variable.

**Parameters:**
_variableName_ - The name of the variable you want to get the current value of

**Alias:**
checkVar, getDate, getVariable

**Example:**
`setVar("test", true);`

`if(getVar("test")) {`
    `sendMessage('Test');`
`}`

***

### setVar(String variableName, Object value)
Sets the value of a given variable.

**Parameters:**
_variableName_ - The name of the variable you want to set the current value of
_value_ - The value you want to assign to the variable

**Alias:**
setVariable

**Example:**

`setVar("someBoolean", true);`

`setVar("someNumber", 2);`

`setVar("someFloat", 5.5);`

`setVar("someString", "Hello world!");`

***

### setTempVar(String variableName, Object value)
Sets the value of a given variable temporary for this session only.

**Parameters:**
_variableName_ - The name of the variable you want to set the current value of
_value_ - The value you want to assign to the variable

**Alias:**
setTempVariable

**Example:**

`setTempVar("someBoolean", true);`

`setTempVar("someNumber", 2);`

`setTempVar("someFloat", 5.5);`

`setTempVar("someString", "Hello world!");`

***

### deleteVar(String variableName)
Deletes a given variable including its value not matter if the variable is temporary or not.

**Parameters:**
_variableName_ - The name of the variable you want to delete

**Alias:**
delVar, deleteVariable

**Example:**

`deleteVar("someBoolean");`

`deleteVar("someNumber");`

***

### setDate(String variableName)
Sets a given variable to the current date.

**Parameters:**
_variableName_ - The name of the variable you want to set to the current date

**Example:**

`setDate("someDate");`

`date = getVar("someDate");`

`date.addMinute(5).addDay(5);`

`sendMessage(date.hasPassed());` -> Prints false

`date.addDay(-6);`

`sendMessage(date.hasPassed());` -> Prints true

***

### setTempDate(String variableName)
Sets a given variable to the current date temporary for this session only.

**Parameters:**
_variableName_ - The name of the variable you want to set to the current date

**Example:**

`date = setTempDate("someDate");`

`date.addMinute(5).addDay(5);`

`sendMessage(date.hasPassed());` -> Prints false

`date.addDay(-6);`

`sendMessage(date.hasPassed());` -> Prints true