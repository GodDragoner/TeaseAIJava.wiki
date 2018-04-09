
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

### showCategoryVideo(String type)
Plays a video file of a certain type.

**Parameters:**

_type_ - The [type](https://github.com/GodDragoner/TeaseAIJava/wiki/Media-Types) you want the video to belong to 

**Example:**

`showCategoryVideo("BLOWJOB");`

***

### showCategoryVideo(String type, int secondsToWait)
Plays a video file of a certain type and waits for x seconds.

**Parameters:**

_type_ - The [type](https://github.com/GodDragoner/TeaseAIJava/wiki/Media-Types) you want the video to belong to 

_secondsToWait_ - The amount of seconds you want to wait before continuing

**Example:**

`showCategoryVideo("BLOWJOB", 5);`

***

### stopVideo()
Stops playing the current video.

**Example:**

`stopVideo();`

***

### isPlayingVideo()
Returns whether a video is currently being played.

**Example:**

```
if(isPlayingVideo()) {
   stopVideo();
}
```

***