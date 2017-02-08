A MASHUP APPLICATION IN WEB DEVELOPMENT

Programming Approach

Overview :

Designed a web application which would accept a image as a input and would identify the celebrities in the image, It would also display the tweets about the identified celebrities.

Designed consists of 3 view's.

Login view - With Twitter Login Feature.
Register View - To register in to the application
Home View - To classify the image and to retrieve the tweets.


It also consists of 2 factory methods.

IBMFactory - Consists of services to interact with IBM Watson.
TwitterFactory - Consists of services to interact with Twitter.

The Controllers and Factories Used can be found in this image:

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/Hirarchy.png)


Tools or Technologies Used :

HTML/CSS
AngularJS
JSLint
Brackets

Code Explanation

Connecting to Twitter

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/TwitterOauth.png)

The above code is used to perform these following operations
Gain access token to act on behalf of user account.
Authorize the HTTP requests to send to Twitter’s API.

ConnectTwitter() is used to connect to the twitter application. OAuth.popup() is used to trigger a popup that asks the user to connect with their Twitter account. If the operation is successful we resolve the promise by calling deferred.resolve().

Get Tweets from Twitter
![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/GetTweetsCode.png)

The above is used to asynchronously download the tweets from twitter about the celebrities. 20 Tweets about the celebrities are downloaded and displayed to the user. Combination of both recent and popular tweets about the celebrities are displayed to the user.

Classify people in Image
![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/DetectImage.png)

The above code is used to detect the people in the image. An ajax call is made to IBM Watson visual recognition service to achieve the functionality. The returned JSON result is parsed and displayed to the user.

Application Screenshots

Twitter Login
![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/HomeScreen.png)

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/TwitterPop.png)

Image Input
![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/Obama.png)
After giving the image URI as a input and upon clicking classify button People in the image will be identified and tweets about them will be downloaded and displayed to user.

Data about the People Identified
![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/Obama_Data.png)

Tweets about the People Identified
![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/ObamaTweets.png)

Aother Input
![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/Classify.png)

![](https://github.com/krishna578/ASE-Lab-Assignments/blob/master/Lab%203/Screenshots/Tweets.png)











