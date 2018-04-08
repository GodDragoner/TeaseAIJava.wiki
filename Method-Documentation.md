# Variables

## getVar(String variableName)
Get the value of a variable

### Parameters:
_variableName_ - The name of the variable you want to get the current value of

### Alias:
checkVar, getDate, getVariable

### Example:
`setVar("test", true);`

`if(getVar("test")) {`
    `sendMessage('Test');`
`}`

Test
***


## setVar(String variableName, Object value)
Set the value of a given variable

### Parameters:
_variableName_ - The name of the variable you want to set the current value of
_value_ - The value you want to assign to the variable

### Alias:
setVariable

### Example:
`setVar("someBoolean", true);`
`setVar("someNumber", 2);`
`setVar("someFloat", 5.5);`
`setVar("someString", "Hello world!");`
