
### showImage(String path)
Shows an image file that matches the given path.

**Parameters:**

_path_ - The path you want to show an image file from

**Alias:**
showPicture, displayImage, displayPicture

**Example:**

`showImage("Images/SomeImages/leaf.jpg");`

***

### showImage(String path, int secondsToWait)
Shows an image file that matches the given path and waits for x seconds.

**Parameters:**

_path_ - The path you want to show an image file from

_secondsToWait_ - The amount of seconds you want to wait before continuing

**Alias:**
showPicture, displayImage, displayPicture

**Example:**

`showImage("Images/SomeImages/leaf.jpg", 5);`

***

### showCategoryImage(String type)
Shows an image file of a certain type.

**Parameters:**

_type_ - The [type](https://github.com/GodDragoner/TeaseAIJava/wiki/Media-Types) you want the picture to belong to 

**Alias:**
showCategoryPicture, displayCategoryImage, displayCategoryPicture

**Example:**

`showCategoryImage("BLOWJOB");`

***

### showCategoryImage(String type, int secondsToWait)
Shows an image file of a certain type and waits for x seconds.

**Parameters:**

_type_ - The [type](https://github.com/GodDragoner/TeaseAIJava/wiki/Media-Types) you want the picture to belong to 

_secondsToWait_ - The amount of seconds you want to wait before continuing

**Alias:**
showCategoryPicture, displayCategoryImage, displayCategoryPicture

**Example:**

`showCategoryImage("BLOWJOB", 5);`

***

### showTeaseImage()
Shows an image from one of the url files that are used for teasing.

**Alias:**
showTeasePicture, displayTeaseImage, displayTeasePicture

**Example:**

`showTeaseImage();`

***

### showTeaseImage(int secondsToWait)
Shows an image from one of the url files that are used for teasing and waits for x seconds.

**Parameters:**

_secondsToWait_ - The amount of seconds you want to wait before continuing

**Alias:**
showTeasePicture, displayTeaseImage, displayTeasePicture

**Example:**

`showTeaseImage(5);`

### lockImages()
Prevents the domme from changing the current image when she is talking. (Usually the domme changes the shown picture everytime she sends a message to a picture that is selected from her active set)

**Example:**

`lockImages();`

### unlockImages()
Allows the domme to change the current image when she is talking to one of her active set.

**Example:**

`unlockImages();`