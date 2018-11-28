So you might want to convert files and whole personalities from Tease AI to Tease AI Java or just want to get started and understand how stuff works in Tease AI Java compared to the original Tease AI. Then this is the place to visit.

## Setting/Creating flags  
`@SetFlag(AV_Pins)` **(TAI)** <===> **(TAJ)** `setVar('AV_Pins', true);`   

## Setting/Creating temp flags   
`@TempFlag(AV_Pins)` **(TAI)** <===> **(TAJ)** `setTempVar('AV_Pins', true);`   

## Setting/Creating Variables
`@SetVar[AV_GameGo]=[0]` **(TAI)** <===> **(TAJ)** `setVar('AV_GameGo', 0);`   

## Setting temp variables 
`NONE` **(TAI)** <===> **(TAJ)** `setTempVar('AV_GameGo', 0);`      

## Deleting/Removing Variables/Flags
**(TAI)**   
* `@DeleteFlag(SissyMode)`   
* `NONE`   

**(TAJ)**   

* `delVar('SissyMode');`  
* `delVar('AV_GameGo');`   

## Getting Variables
`NONE` **(TAI)** <===> **(TAJ)** `getVar('AV_GameGo');`   

## Changing Variables
`@ChangeVar[AV_GameGo]=[AV_GameGo]+[1]` **(TAI)** <===> **(TAJ)** `setVar('AV_GameGo', getVar('AV_GameGo') + 1);`   

You could also use `setVar('AV_GameGo', getVar('AV_GameGo', 0) + 1);` to make sure the default value for _AV_GameGo_ is 0 (and then incremented by 1) if it does not exist   

## Checking flags
`@Flag(SissyMode)` **(TAI)** <===> **(TAJ)** `if(getVar('SissyMode')) {.... do stuff here}`  
`@Flag(SissyMode, SlutMode)` **(TAI)** <===> **(TAJ)** `if(getVar('SissyMode') && getVar('SlutMode')) {//... do stuff here}`  

## Checking flags (or condition) 
**(TAI)**   

`@FlagOr(Annoyed,VAnnoyed) @NullResponse @ChangeVar[BadDays]=[BadDays]+[1] @SetFlag(Day1Bad)`   
 
**(TAJ)**   
``` 
if(isVar('Annoyed') && getVar('Annoyed') || isVar('VAnnoyed') && getVar('VAnnoyed')) {
   setVar('BadDays', getVar('BadDays', 0) + 1);
   setVar('Day1Bad', true);
} 
```  
Why the _isVar_ in front of it? Because _isVar_ checks if the var actually exists. If it does not exist (was never set or deleted) _getVar('flag')_ will return null and throw an error however we can also set the flag to false in that case it exists but _getVar('Flag')_ will return false.


## Check flag with goto
**(TAI)**   
``` 
@NullResponse @CheckFlag(ChallengeGiven) @SetFlag(ChallengeGiven)
@NullResponse @ChangeVar[BadDays]=[BadDays]+[1] @SetFlag(Day1Bad)
(ChallengeGiven)
@NullResponse @SetFlag(AllHardCDone)
```   

**(TAJ)**   
``` 
if(!isVar('ChallengeGiven') || !getVar('ChallengeGiven')) {
   setVar('ChallengeGiven', true);
   setVar('BadDays', getVar('BadDays', 0) + 1);
   setVar('Day1Bad', true);
} 

setVar('AllHardCDone', true);
```  

## Not flag
**(TAI)**   

`@NotFlag(Happy) @NullResponse @ChangeVar[BadDays]=[BadDays]+[1] @SetFlag(Day1Bad)`   
 
**(TAJ)**   
``` 
if(!isVar('Happy') || !getVar('Happy')) {
   setVar('BadDays', getVar('BadDays', 0) + 1);
   setVar('Day1Bad', true);
} 
```

## Chance
**(TAI)**   

`@NullResponse @Chance70(Ask) @Goto(End)`   
 
**(TAJ)**   
``` 
if(randomInteger(1, 100) <= 70) {
   //Call ask method or do whatever you want to replace the @Chance70(Ask)
   ask();
} else {
   //Call end method or do whatever you want to replace the @Goto(End)
   end();
}
```   

## Random Answer   
`@RT(But...,But its not that easy...)` **(TAI)** <===> **(TAJ)** `selectRandom('But...', 'But its not that easy...');`  

## Answers/User input
**(TAI)**   
``` 
@RT(Are you set at a too low or too high level?,Is your current level too high or too low) #DT
[low]Well then! #DT @Goto(BumpUp)
[high]Oh! #DT @Goto(BumpDown)
```    
 
**(TAJ)**   
https://github.com/GodDragoner/TeaseAIJava/wiki/Answer-Object

## Date difference
**(TAI)**   

`@NullResponse @Variable[#DateDifference(KitchenVacuum, Days)]>=[7] @Goto(CleanKitchen)`   
 
**(TAJ)**   
``` 
if(getVar('KitchenVacuum').addDay(7).hasPassed()) {
   //Do stuff here that has to do with CleanKitchen or call a function
} 
```    

## Vocabularies
`#SlaveName` **(TAI)** <===> **(TAJ)** https://github.com/GodDragoner/TeaseAIJava/wiki/Vocabulary   

## Responses
**(TAJ)** https://github.com/GodDragoner/TeaseAIJava/wiki/Responses  

## CallReturn/Run
`@CallReturn(CR\End\Farewell.txt)` **(TAI)** <===> **(TAJ)** `run('CR/End/Farewell.js');`  

## End
`@End` **(TAI)** <===> **(TAJ)** Files automatically end when there is nothing more to execute  

## Random 
`@Wait(#Random(2,7))` **(TAI)** <===> **(TAJ)** `sleep(randomInteger(2, 7));`  

## If
**(TAI)**   
1:   
```
@If[UpdateDenialLevel]>[TimeToUpdate]Then(Update) 
@NullResponse @ChangeVar[BadDays]=[BadDays]+[1] @SetFlag(Day1Bad)
(Update)
@NullResponse @SetFlag(AllHardCDone)  
```
2:   
```
@If[DenialLevelNr]=[15]Then(Level15)
@NullResponse @ChangeVar[BadDays]=[BadDays]+[1] @SetFlag(Day1Bad)
(Level15)
@NullResponse @SetFlag(AllHardCDone)  
```
 
**(TAJ)**   
1:   
``` 
if(getVar('UpdateDenialLevel', 0) <= getVar('TimeToUpdate', 0)) {
   setVar('BadDays', getVar('BadDays', 0) + 1);
   setVar('Day1Bad', true);
}
 
setVar('AllHardCDone', true);
```  
2:   
``` 
if(getVar('DenialLevelNr', 0) != 15) {
   setVar('BadDays', getVar('BadDays', 0) + 1);
   setVar('Day1Bad', true);
}
 
setVar('AllHardCDone', true);
```  

## Goto
In this case you will start to notice that this might seem a little odd and that's because goto statements don't exist in TAJ because it relies on javascript where line jumping is not possible like this. You will always need to call a function to skip lines or have some sort of if block. So if you want to do it simple you can just replace gotos with dedicated functions quite easily:   
**(TAI)**   
``` 
@NullResponse @Flag(hello) @Goto(test)
@NullResponse @ChangeVar[BadDays]=[BadDays]+[1] @SetFlag(Day1Bad)
@NullResponse @Goto(test2)
(test)
@NullResponse @SetFlag(AllHardCDone)  
(test2)
```  
**(TAJ)**    
``` 
if(isVar('flag') && getVar('flag')) {
   test();
} else {
   setVar('BadDays', getVar('BadDays', 0) + 1);
   setVar('Day1Bad', true);
   test2();
}

function test() { 
   setVar('AllHardCDone', true);
   test2();
}

function test2() { 
   //More code
}
``` 

There are also many occassions where functions are not needed to replace gotos and instead you can just use if statements to skip a specific segment (CheckFlag or something along those lines) as already shown above in the if and checkflag segment.