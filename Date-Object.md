### Methods
**date::before(TeaseDate date)**
_Returns whether this date is set to a date before the date given_

**date::after(TeaseDate date)**
_Returns whether this date is set to a time after the date given_

**date::sameDay(TeaseDate date)**
_Returns whether both dates are set to the same day (no matter the hours, minutes etc.)_

**date::hasPassed()**
_Returns whether this date has already passed_

### Okay, I get it but still I want an example
```
        if (!getDate(VARIABLE_NEXT_PUNISHMENT_DAY).sameDay(setDate())) {
            sendMessage("You've been skipping punishment day %SlaveName%!");
        }

        //Set the date to the next thursday (today is thursday)
        setDate(VARIABLE_NEXT_PUNISHMENT_DAY).addDay(7).setHour(0).setMinute(0).setSecond(0));
```