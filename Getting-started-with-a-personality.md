First of all you will need to create a folder for your personality inside the "Personalities" folder of your Tease-AI Java installation.
To make your personality work you'll need 2 files. First of all a personality.properties file inside your personality folder. Currently it should contain this information:

```
version=1.0
name=Default Personality
```

Both version and name should be self explanatory.

The second file you'll need is the main.js file. This file is the file that is started/executed whenever your personality is started inside the program. You can put whatever code you want into this file. You can just start a session directly in the file, you can start running other startup scripts or whatever you'd like to do whenever the personality is started.