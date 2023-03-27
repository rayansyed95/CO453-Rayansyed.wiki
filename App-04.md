# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
*to be inserted by the student*
![UML case diagram](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/App%204%20Use%20Case%20Diagram.png)
### UML: Class Diagram
*to be replaced by the student*
![Class Diagram](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4ClassDiag.png)
## Testing
![Testing](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4Sc1.png)
![Testing](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4Sc2.png)
![Testing](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4Sc3.png)
![Testing](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4Sc4.png)
![Testing](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4Sc5.png)
![Testing](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4Sc6.png)
![Testing](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4Sc7.png)
![Testing](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4Sc8.png)
![Testing](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A4Sc9.png)
### Black Box Testing
*NONE*
## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement: Like / Dislike / Comment / Delete can be added in main menu
2. Extension: Login System in future
3. Extension: A web version and / or a mobile version in future
4. Better UI / UX can be implemented 
5. Limitations: Currently limited to only text based posts (in both cases)