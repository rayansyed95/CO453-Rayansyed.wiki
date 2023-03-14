# App01: Distance Converter
## Description
This App allows the user to convert distances in miles, feet and meters.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Displays the application's name and the name of the developer as a heading.
2. Allows the user to input a valid distance measured in miles.
3. Converts the distance to feet.
4. Displays the equivalent distance in feet.
5. Allows the user to input a distance measured in feet and convert it to miles.
6. Allows the user to input a distance measured in miles and convert it to meters.
The input and output fields accepts decimal numbers. The app can rely on the fact that 1 mile is equal to 5280 feet and 1 mile contains 1609.34 meters.

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

7. Asks the user to choose the unit to convert Miles, Feet, or Metres.
8. Asks the user to select the unit to convert to, which could be Miles, Feet, or Metres.
9. Converts the entered distance from the "from" unit to the "to" unit as per the user's selections.
10. Displays the converted distance in the "to" unit.
11. Displays an error message if the entered distance is invalid.
12. Displays an error message if the selected unit choice is invalid.


## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*

![Class Diagram](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/class.png)

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/Sc1.png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
![Screen Shot](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/Sc2.png)

### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![Screen Shot](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/Sc3.png)

### Screen Shot 4
Screen shots showing that the outstanding features are working
![Screen Shot](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A1All.png)

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 3.0 | 15840 | 15840 |ok |
| 02 | Feet to Miles | feet = 20000 | 3.7878788 | 3.7878788 | ok|
| 03 | Miles to Metres | miles = 2.0 | 3218.69 | 3218.69 | ok|
| 04 | Metres to Miles | metres = 4000 | 2.485485 | 2.485485 | ok|
| 05 | Metres to Feet | metres = 5 | 16.4042 | 16.4042 | ok|
| 06 | Feet to Metres | feet = 7 | 2.1336 | 2.1336 | ok|

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Error Message & repeat | Error Message & repeat |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Error Message & repeat | Error Message & repeat |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Error Message & repeat | Error Message & repeat |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. May be use some UI feature to make it more attractive for user
2. The display of output numbers can be formatted, like thousand separators
3. More units choice can be given to the users
4. The user at the end of each conversion can be given a choice to either end the conversion or resume the program
5. Rounding off the result based on the precision that the user wants