### playAudio(String path)
Plays an audio file that matches the given path.

**Parameters:**

_path_ - The path you want to play an audio file from

**Alias:**
playSound

**Example:**

`playAudio("Sounds/SomeSounds/run.mp3");`

`playAudio("Sounds/SomeSounds/run*.mp3");` -> Selects file at random from all files that start with run and end with .mp3

`playAudio("Sounds/SomeSounds/*.mp3");`

`playAudio("Sounds/SomeSounds/*.{mp3,wav}");`


***

### playAudio(String path, boolean wait)
Plays an audio file that matches the given path and if wait is true waits for the audio file to end before continuing.

**Parameters:**

_path_ - The path you want to play an audio file from

_wait_ - Whether you want to wait for the audio file to end

**Alias:**
playSound

**Example:**

`playAudio("Sounds/SomeSounds/run.mp3", true);`

***

### stopAudio()
Stops all audio that is being played right now.

**Example:**

`stopAudio();`

***

### stopAudio(String path)
Stops the specific audio file if it is being played right now.

**Parameters:**

_path_ - The path to the audio file that you want to stop playing

**Example:**

`stopAudio("Sounds/SomeSounds/run.mp3");`

***
