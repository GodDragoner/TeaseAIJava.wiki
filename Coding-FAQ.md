### How do I run/execute another file?
Use the run method for this.
Example:

`run("Modules\Tease\first.js")`

The path is always based on your main personality directory. Which means the absolute/resulting path for this would look something like this: _D:\Programs\Java AI\Personalities\YourPersonalityFolderName\Modules\Tease\first.js_

You can also use the native load method of java nashorn, however the path now refers to the main directory of the tease ai java installation which means the code would look something like this:

`run("Personalities\YourPersonalityFolderName\Modules\Tease\first.js")`

I do not recommend this method because whenever your personality folder name changes (for example if you change the version and append it to the name: "Example Personality 1.1") it will break.

***

