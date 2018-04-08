# Media Method Documentation

### playAudio(String path)
Plays an audio file that matches the given path.

**Parameters:**

_path_ - The path you want to play an audio file from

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

**Example:**

`playAudio("Sounds/SomeSounds/run.mp3", true);`


***

### playVideo(String path)
Plays a video file that matches the given path.

**Parameters:**

_path_ - The path you want to play a video file from

**Example:**

`playVideo("Videos/SomeVideos/talkingDog.mp4");`


***

### playVideo(String path, boolean wait)
Plays a video file that matches the given path and if wait is true waits for the video file to end before continuing.

**Parameters:**

_path_ - The path you want to play a video file from

_wait_ - Whether you want to wait for the video file to end

**Example:**

`playVideo("Videos/SomeVideos/talkingDog.mp4", true);`

***

### showImage(String path)
Shows an image file that matches the given path.

**Parameters:**

_path_ - The path you want to show an image file from

**Example:**

`showImage("Images/SomeImages/leaf.jpg");`

***

### showImage(String path, int secondsToWait)
Shows an image file that matches the given path and waits for x seconds.

**Parameters:**

_path_ - The path you want to show an image file from

_secondsToWait_ - The amount of seconds you want to wait before continuing

**Example:**

`showImage("Images/SomeImages/leaf.jpg", 5);`