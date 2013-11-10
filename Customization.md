### Preparing the customized graphic elements
#### Launcher Icon

The app launcher icon needs to be provided in 9 different sizes:

* Icon.png: 57x57 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Icon.png).
* Icon@2x.png: 114x114 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Icon@2x.png).
* Icon-60@2x.png: 120x120 px.
* Icon-72.png: 72x72 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Icon72.png).
* Icon-72@2x.png: 144x144 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Icon-72@2x.png). 
* Icon-76.png: 76x76 px.
* Icon-76@2x.png: 152x152 px.
* Icon-512.png: 512x512 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Icon-512.png).
* Icon-512@2x.png: 1024x1024 px.[Example](https://raw.github.com/libreliodev/iOS/master/Wind/Icon-512@2x.png).

#### Splash Screen

The splash screen appears briefly when the app is launched. It needs to be provided in 7 versions:

* Default.png: splash screen on iPhone 3 - 320x480 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Default.png).
* Default@2x.png: splash screen on iPhone 4 retina - 640x960 px.  [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Default@2x.png).
* Default-568h@2x.png: splash screen on iPhone 5 - 640x1136 px.  [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Default-568@2x.png)
* Default-Landscape.png: splash screen on iPad in landscape mode - 1024x768 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Default-Landscape.png).
* Default-Landscape@2x.png: splash screen on iPad Retina in landscape mode - 2048x1536 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Default-Landscape@2x.png).
* Default-Portrait.png: splash screen on iPad in portrait mode - 768x1024 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Default-Portrait.png).
* Default-Portrait@2x.png: splash screen on iPad Retina in portrait mode - 1536x2048 px. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Default-Portrait@2x.png).

 

#### Generic cover

The generic cover is used inside the Newsstand icon, and on the App Store. It needs to be provided in 2 sizes:

* generic.png: 300 px in larger dimension. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/wind-generic.png).
* generic-512@2x.png: 1024 px in larger dimension.
 

#### Grid background

The  grid background needs to be provided in 1024x1024 size, and named  Magazines_background.png. [Example](https://raw.github.com/libreliodev/iOS/master/Wind/Magazines_background.png).


### Building the customized app
The customized app can be built by adding a new target. In order to do so:

1- create a directory with all specific resources for the app. This should include a file called application.plist, and specific pngs  listed [here](Graphic Customization).

2- create a new target by duplicating the "empty" target. The empty target contains all common resources and classes required.

3- add the application resources directory to the new target

<img alt="build" src="http://www.librelio.com/images/readme/readme0.png" width="800">

4- in the target build settings, under Packaging, change info.plist File, and change Product Name

<img alt="build" src="http://www.librelio.com/images/readme/readme1.png" width="800">

5- in the target summary, enter the Bundle Identifier for your app 

<img alt="build" src="http://www.librelio.com/images/readme/readme2.png" width="800">

 