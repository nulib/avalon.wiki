## Summary of the Problem

Media no longer plays back in the Google Chrome Browser, while the player loads it shows only zeroes for the duration. 

First noticed on 23 May 2017 with Google Chrome 58.0.3029.110, although this may apply to previous versions of Google Chrome.  

_Note that while the video post loads, the duration in the scrubber bar shows a length of 00:00._
![Avalon 4 Error](http://imgur.com/QFXDOuq.png)


## Resolution

1. Open Google Chrome and enter `chrome://settings/content` into the address bar.
1. Scroll to the *Flash* section of the window that appears.  ![Flash Section of Chrome](http://imgur.com/4BcxhWX.png)
1. Ensure that the radio button for _Block sites from running Flash_ is *not* selected.  By default the recommended _Ask first..._ radio button should be selected.
1. Click on the manage _Manage Exceptions_ button ![Flash Exceptions Pane](http://imgur.com/jaVaM3G.png)
  1.  Enter the `media.northwestern.edu` into the text box.  
  1.  Click on the _Done_ button
1.  Reload the Chrome tab containing the Avalon media object you wish to stream, it should now play.