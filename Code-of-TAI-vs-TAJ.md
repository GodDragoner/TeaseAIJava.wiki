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
if(getVar('Annoyed') || getVar('VAnnoyed')) {
   setVar('BadDays', getVar('BadDays', 0) + 1);
   setVar('Day1Bad', true);
} 
```  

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
if(!getVar('ChallengeGiven')) {
   setVar('ChallengeGiven', true);
   setVar('BadDays', getVar('BadDays', 0) + 1);
   setVar('Day1Bad', true);
} 

setVar('AllHardCDone', true);
```  