# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to FaceBook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/App%2004%20Use%20Case%20Diagram.jpg" />

### UML: Class Diagram (16 Marks)
<img src="https://https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Class%20diagram.jpg"/>

## Testing (18 marks)
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/app%2004%20console%20screenshot.png"/>

### Black Box Testing
*NONE*
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Currently, the application is very limited, fulfilling only the basic requirements of a social networking app (Message post, Photo post, likes, unlikes, comments and news feed.
2. It would be better if the app was able to add friends and then use the above mentioned features, and that would at least make the app look realistic.
3. Would have been better if we had completed all the requirements on both, the console and the web version. As of now, some features were added using the console version, while others were done using the web version, which makes it a bit confusing to understand the overall coding process.
4. The News feed of the app only shows what a user can do. However, it should have a feature to show the news feed of other users, which is the case of real-life social networking applications.
5. The web version of the app is very boring and not attractive at all. It would be better if we had worked a little on the appearance, design of the app to make it more attractive and give it a user-friendly look. Additionally, it only displays the above highlighted features, which feels like a user is sending a message or an image to themselves!