# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram
![App 03](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/UML%20Use%20Case%20-%20Use%20case%20diagram.png)
### UML: Class Diagram 
![App 03](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A3%20Class%20diagram.png)
## Testing
### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Grade Check | marks = 30 | Fail | Fail |ok |
| 02 | Grade Check | marks = 45 | Grade D | Grade D | ok|
| 03 | Grade Check | marks = 55 | Grade C | Grade C | ok|
| 04 | Grade Check | marks = 65 | Grade B | Grade B | ok|
| 05 | Grade Check | marks = 75 | Grade A | Grade A | ok|
| 06 | Min Marks | marks: 10,20,30,40,50,60,70,80,90,95 | 10 | 10 | ok|
| 07 | Max Marks | marks: 10,20,30,40,50,60,70,80,90,95 | 95 | 95 | ok|
| 08 | Average Marks | marks: 10,20,30,40,50,60,70,80,90,95 | 54.5 | 54.5 | ok|
| 09 | Grade Profiles | marks: 10,20,30,40,50,60,70,80,90,95 | 30% Fail, 10% in D, 10% in C, 10% in B. 40% in A | As expected | ok|

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Negative Marks | marks = -52 | Error Message & repeat| Error Message & repeat | Ok |
| 02 | Non-numerical marks | marks = abc | Error Message & repeat | Error Message & repeat | Ok |
| 03 | Marks above 100 | marks = 155 | Error Message & & repeat | Error Message & repeat | Ok |
### Console Screen Shot
*Screen shots to be inserted by the student, should include examples of each of the 3 output methods using a unique list of student names*

![App03](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A3Sc1.png)
![App03](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A3Sc2.png)
![App03](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A3Sc3.png)
![App03](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A3Sc4.png)
![App03](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A3Sc5.png)

### Results of Unit Testing
*Unit testing screen shot to be inserted by the student*
## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Tabular display of results
2. Arrays can be used to store students data belonging to different classes or courses
3. Graphical display of grade profile in form of pie - charts
4. More functionality can be added. Like A complete student profile based on all subject results
5. Improvement in testing / validation. 