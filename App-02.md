# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*

![UML Activity Diagram](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/Activity%20Diagram%20App2.png)

### UML Class Diagram
*The student should add a full class diagram here*

![UML Class Diagram](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/UML%20diagram.png)
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A2Sc1.png)
![BMI Calculator](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A2Sc2.png)
![BMI Calculator](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A2Er1.png)
![BMI Calculator](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A2Er2.png)
![BMI Calculator](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/A2Er3.png)  

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625m, weight = 45.5Kg | BMI = 17.2 |17.2| Ok |
| 02 | Underweight max | height = 1.625m, weight = 48Kg | BMI = 18.2 |18.2| Ok |
| 03 | Normal min | height = 1.625m, weight = 52Kg | BMI = 19.7 |19.7 Ok |
| 03 | Normal max | height = 1.625m, weight = 65Kg | BMI = 24.6 |24.6| Ok |
| 05 | Overweight min | height = 1.625m, weight = 70Kg | BMI = 26.5 |26.5| Ok |
| 06 | Overweight max | height = 1.625m, weight = 78Kg | BMI = 29.5 |29.5| Ok |
| 07 | Obese Class I min | height = 1.625m, weight = 80Kg | BMI = 30.3 |30.3| Ok |
| 08 | Obese Class I max | height = 1.625m, weight = 92Kg | BMI = 34.8 |34.8| Ok |
| 09 | Obese Class II min | height = 1.625m, weight = 93Kg | BMI = 35.2 |35.2| Ok |
| 10 | Obese Class II max | height = 1.625m, weight = 105Kg | BMI = 39.8 |39.8| Ok |
| 11 | Obese Class III min | height = 1.625m, weight = 106Kg | BMI = 40.1 |40.1| Ok |
| 12 | Obese Class III max | height = 1.625m, weight = 130Kg | BMI = 49.2 |49.2| Ok |
| 13 | Underweight min | height = 5.331ft, weight = 95lb | BMI = 16.3 |16.3| Ok |
| 14 | Underweight max | height = 5.331ft, weight = 107lb | BMI = 18.4 |18.4| Ok |
| 15 | Normal min | height = 5.331ft, weight = 110lb | BMI = 18.9 |18.9| Ok |
| 16 | Normal max | height = 5.331ft, weight = 145lb | BMI = 24.9 |24.9| Ok |
| 17 | Overweight min | height = 5.331ft, weight = 148lb | BMI = 25.4 |25.4| Ok |
| 18 | Overweight max | height = 5.331ft, weight = 170lb | BMI = 29.2 |29.2| Ok |
| 19 | Obese Class I min | height = 5.331ft, weight = 175lb | BMI = 30.1 |30.1| Ok |
| 20 | Obese Class I max | height = 5.331ft, weight = 200lb | BMI = 34.4 |34.4| Ok |
| 21 | Obese Class II min | height = 5.331ft, weight = 205lb | BMI = 35.2 |35.2| Ok |
| 22 | Obese Class II max | height = 5.331ft, weight = 230lb | BMI = 39.5 |39.5| Ok |
| 23 | Obese Class III min | height = 5.331ft, weight = 235lb | BMI = 40.4 |40.4| Ok |
| 24 | Obese Class III max | height = 5.331ft, weight = 250lb | BMI = 42.9 |42.9| Ok |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Option to add age and show any age based recommendations
2. Options to choose yes or no for BAME, to display a message for them in the end
3. Functions can be created to take input as parameters and the output
4. Functionality to convert imperial values to matric values and vise versa
5. Recommendations message based on BMI 