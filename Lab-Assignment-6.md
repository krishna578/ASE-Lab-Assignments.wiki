ASE LAB-Assignment6

QUESTION

Create a Cardboard App specifically a Treasure Hunt game with spatial audio,head tracking and event handling features.

PROGRAMMING APPROACH

OVERVIEW

Developed a Treasure Hunt app, a basic game which demonstrates the following core features of the Google VR SDK:

Binocular rendering: A split-screen view for each eye in VR.
Spatial audio: Sound seems to come from specific areas of the VR world.
Head movement tracking: The VR world view updates as the user moves their head.
Trigger input: The user can interact with the VR world by pressing a button.

Rendering Spatial Audio

The onCreate() method initializes the 3D audio engine. The second parameter in the constructor of GvrAudioEngine allows the user to specify a rendering mode defining the spatialization fidelity.

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab6/ScreenShots/SA-1.PNG)

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab6/ScreenShots/SA-2.PNG)

Handling inputs

Cardboard viewers include a trigger button which uses a touch simulator. When you pull the trigger, the viewer touches your phone's screen. These trigger events are detected by the Google VR SDK for you.

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab6/ScreenShots/Handling%20Inputs.PNG)

To provide custom behavior when the user pulls the trigger, override GvrActivity.onCardboardTrigger() in your app's activity. In the Treasure Hunt app, for example, when you find a treasure and pull the trigger, the cube moves to a new place.

APPLICATION SCREENSHOTS

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab6/ScreenShots/Screenshot_20170301-185630.png)

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab6/ScreenShots/Screenshot_20170301-205403.png)

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab6/ScreenShots/Screenshot_20170301-205413.png)

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab6/ScreenShots/Screenshot_20170301-205416.png)

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab6/ScreenShots/Screenshot_20170301-205333.png)

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab6/ScreenShots/Screenshot_20170301-205343.png)


QUESTION 
Innovative Smart Watch Application.(Already Done in Lab-5)

Programming Approach

Designed a smart watch application that recieves weather notifications .Used Open Weather API to get the weather of the city using the unique ID provided by openweather.com. Used HTTP web services to fetch the data from OpenWeather.com

“http://api.openweathermap.org/data/2.5/weather?id=4273857&units=metric&appid=a149d0dfbedce700edce4a82cccb6c32”

ID – City ID - Units – Metric [will return result in Celsius] AppID – Unique ID Created by open Weather to access web services.


![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab5/Screenshots/Smart%20Watch.jpg)



