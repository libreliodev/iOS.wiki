The slide show module displays a series of (local only) photos. The photos should be saved in .jpg or .png formats. The name of the photos can be chosen freely, but it should end with an underscore and the photo number inside the slide show, for exemple:

_10 photo slide show:_

    Photo_1.png
    Photo_2.png
    Photo_3.png
    Photo_4.png
    Photo_5.png
    Photo_6.png
    Photo_7.png
    Photo_8.png
    Photo_9.png
    Photo_10.png
 
To display the slide show, insert a link with the photo with the highest number, for example:

_10 photo slide show:_

    http://localhost/Photo_10.png
 

Here are some simple examples:

_4 photo slide show inside publication:_

    http://localhost/nomphoto_4.png
 

_5 photo slide show in full screen:_

    http://localhost/nomphoto_5.png?warect=full
 

_10 photo slide show inside document with autoplay:_

    http://localhost/nomphoto_10.png?waplay=auto
 

Note: the above example only displays the photo 10 of the slide show, allowing the user to swipe to see the other photos. The argument wadelay should be used  additionally for the slide show to display all photos automatically.

 

To specify the transition between photos, the watransition argument should be used. Possible values are:

* watransition=movein: scrolling from left to right  (default value)
* watransition=none: no transition
 

For exemple:

_10 photo slide show, transition from left to right:_

    http://localhost/nomphoto_10.png?watransition=movein

or
    
    http://localhost/nomphoto_10.png


_10 photo slide show, no transition between photos (to be used for example for 360° photos):_

    http://localhost/nomphoto_10.png?watransition=none
 

To specifiy a delay between photos, the wadelay argument should be used:

* wadelay=xxxx: xxxx ms between each photo
 

For example:

_10 photo slide show, autoplay, 2 s between each photo:_

    http://localhost/nomphoto_10.png?waplay=auto&wadelay=2000
 
 

 

 

When the photos do not fill all the module area, they are displayed on a black bachground. It is nevertheless possible to use another color using the argument wabgcolor:

* wabgcolor=white: photos are displayed on a white background
 

For example:

_10 photo slide show, autoplay, 2 s between each photo, white background:_

    http://localhost/nomphoto_10.png?waplay=auto&wadelay=2000&wabgcolor=white
 