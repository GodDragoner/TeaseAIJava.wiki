
### playVideo(String path/url)
Plays a video file that matches the given path.

**Parameters:**

_path_ - The path you want to play a video file from

**Alias:**
showVideo, displayVideo

**Example:**

```
playVideo("Videos/SomeVideos/talkingDog.mp4", true);
playVideo("http://techslides.com/demos/sample-videos/small.mp4", true);
```

***

### playVideo(String path/url, boolean wait)
Plays a video file that matches the given path and if wait is true waits for the video file to end before continuing.

**Parameters:**

_path_ - The path you want to play a video file from

_wait_ - Whether you want to wait for the video file to end

**Alias:**
showVideo, displayVideo

**Example:**

```
playVideo("Videos/SomeVideos/talkingDog.mp4", true);
playVideo("http://techslides.com/demos/sample-videos/small.mp4", true);
```

***

### showCategoryVideo(String type)
Plays a video file of a certain type.

**Parameters:**

_type_ - The [type](https://github.com/GodDragoner/TeaseAIJava/wiki/Media-Types) you want the video to belong to 

**Alias:**
playCategoryVideo, displayCategoryVideo

**Example:**

`showCategoryVideo("BLOWJOB");`

***

### showCategoryVideo(String type, int secondsToWait)
Plays a video file of a certain type and waits for x seconds.

**Parameters:**

_type_ - The [type](https://github.com/GodDragoner/TeaseAIJava/wiki/Media-Types) you want the video to belong to 

_secondsToWait_ - The amount of seconds you want to wait before continuing

**Alias:**
playCategoryVideo, displayCategoryVideo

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