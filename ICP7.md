# ICP 7
[Link to Source Code:](https://github.com/emt2017/CS5590WebSpring2018/tree/master/Lab2Mobile)
## Part 1:

<p>
<b>Defining Problem:</b>
<br>

 * 1.Program a new simple version game for CartPole without considering DQN

 * 2.Try the same code with another game like MountainCar-v0(how the scores change? You should be able to analysis the score)

<b>End Outputs: </b>
</p>

**Running CartPole with DQN:**

![](https://github.com/emt2017/CS5590PythonSpring2018/blob/master/pythonlastICPIMG/1.png)
<br>

**Code Ran:**

***

<p>
When the start count button is pressed and the phone is shaken then the step count is increased. When the stop count button is pressed then the steps stop being counted and the step count stays the same.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/2.png)
<br>

***

<b>Step by Step Explanation:</b> I will only post the java code here because the xml is self-explanatory, and it is demonstrated through the pictures.

<b>Step 1: The comments clearly explain what the code does already. The sensor used to detect the step count is the accelerometer in the phone.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/3.png)
<br>

<b>Step 2: googlehomepage.java:</b> These two listeners listen for the start button and stop button to be clicked if the start button is clicked it reinitializes the number of steps and listens for the sensor and when detected increases the number of steps displayed on the textview. When the stop button is pressed it stops listening to the sensor. 
<b>HomePage.java:</b> The homepage is its separate page with separate logout function for the app specific for people who used the manual sign up for their sign in. And I will not post it because it’s an exact copy of the googlehomepage, but without the google logout information.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/4.png)
<br>

<b>Step 3: If the accelerometer is sensed then update the accelerometer. When step is called then it increased the step count and displays it onto the screen when stepListener is detected. The remaining Java files were unchanged, so I will not explain them.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/5.png)
<br>

***


## Part 2:

<p>
<b>Defining Problem:</b> Create an android app that can recognize a face and tell the user if the eyes are open and if the face is smiling. Make “interesting” views.

<b>End Outputs: </b>This is the main page, that lets the user go to picture face recognition, or track faces with video recognition.
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/6.png)
<br>

***

<p>
When photo demo is clicked the user is taken to this page. I could not get a volunteer to test run this on their phone, so I’m not sure if it works correctly, but I believe it does. The home button works correclty and so does the photo demo button activating the activity. I believe the face dection works, but I am not sure if the text view works. Again because I could not find someone willing to test it. 
</p>

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/7.png)
<br>

***

When the Face tracker button is pressed the user is taken to a page like this where it tracks faces using the video camera on the phone, and displays if the face is happy and which eyes are open and closed. This is an example of a happy face with almost closed eyes using the app.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/8.png)
<br>

***

This is the app tracking a face that is not smiling, with the eyes open. The screen shots were taken on the volunteers phone.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/9.png)
<br>

***

<b>Step by Step Explanation:</b> I will only post the java code here because the xml is self-explanatory, and it is demonstrated through the pictures. I will only explain the code I changed since there are nine java file, which were modified from the google face detection api.

<b>Step 1: The mainActivity code just has buttons and listeners. When the buttons are clicked a new intent is created and it starts the corresponding activitys “photoDemo” and “FaceTrack”. 

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/10.png)
<br>

<b>Step 2:</b> In the photoDemo I used this code to determine if the smile, and eye opening probability was high enough to say the face had the eyes open and if they were smiling. The yes or no would then be displayed to the textView. Smile gets the smiling probability, leftOpen and rightOpen get the open eye probability for the corresponding eyes. If both eyes are open then the eyes are determined to be open.

![](https://github.com/emt2017/CS5590WebSpring2018/blob/master/Lab2MobilePics/11.png)
<br>


