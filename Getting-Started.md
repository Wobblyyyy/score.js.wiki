# Getting Started with score.js
Assuming you've already decided you plan on using score.js, there's currently two ways you can obtain the
JavaScript file needed to run it.
## Method #1 - Downloading a release
You can click on the releases tab (or click [here](https://github.com/Wobblyyyy/score.js/releases)) to download a pre-built
release of score.js. From there, you can upload it to wherever you're hosting your website, and include it in HTML pages
just like any other JavaScript file.
## Method #2 - Building it yourself
Building score.js isn't designed to be difficult for anybody, and as a result, it should be pretty easy to do. To get started with building your own score.js implementation or version or whatever you'd like to call it, you should first clone or download this repository. From there, you should download score.js's [build tools](https://github.com/Wobblyyyy/buildTools/releases) if you don't already have it. After you've downloaded the latest version of `buildTools.jar`, place it in the same folder as the directory /src/ - meaning NOT inside of source, but at the same level as it - and open some form of terminal (Command Prompt for Windows, Terminal for most Linux distros) and run the jarfile with:
```
java -jar buildTools.jar`
```
There's a couple optional flags when building score.js, which are detailed in the main readme of this repository, as well as the main readme of buildTools' repository.
