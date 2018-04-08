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

***

### showCategoryImage(String type)
Shows an image file of a certain type.

**Parameters:**

_type_ - The [type](https://github.com/GodDragoner/TeaseAIJava/wiki/Media-Types) you want the picture to belong to 

**Example:**

`showCategoryImage("BLOWJOB");`

***

### showCategoryImage(String type, int secondsToWait)
Shows an image file of a certain type and waits for x seconds.

**Parameters:**

_type_ - The [type](https://github.com/GodDragoner/TeaseAIJava/wiki/Media-Types) you want the picture to belong to 

_secondsToWait_ - The amount of seconds you want to wait before continuing

**Example:**

`showCategoryImage("BLOWJOB", 5);`

***

### showTeaseImage()
Shows an image from one of the url files that are used for teasing.

**Example:**

`showTeaseImage();`

***

### showTeaseImage(int secondsToWait)
Shows an image from one of the url files that are used for teasing and waits for x seconds.

**Parameters:**

_secondsToWait_ - The amount of seconds you want to wait before continuing

**Example:**

`showTeaseImage(5);`
