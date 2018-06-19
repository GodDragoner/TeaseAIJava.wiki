### Enable auto-update support for a personality
For this to work you'll need to add/edit two variables to/in your personality.properties file:
```
updateDownloadZipLink=null
personalityPropertiesLink=null
```

The _personalityPropertiesLink_ is required if you want to enable auto-update support for your personality locally. You'll need to assign a link to it that points at a raw version of your newest personality.properties file. For example: https://raw.githubusercontent.com/skier233/Mischevious/master/personality.properties

**NOTE:** It must be the raw version of the file, there must be no other html stuff on the website.

The _updateDownloadZipLink_ option is required for auto-updating too. It is the link that determines what zip file it will download when it finds a newer version. The link is taken from the link that you are pointing the program at with _personalityPropertiesLink_ which means the local link in the local properties file is irrelevant. Example for such a link: https://github.com/skier233/Mischevious/archive/master.zip