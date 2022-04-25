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
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
6. Allows users a choice of imperial units or metric units 
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.

**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
9. A Mobile Phone App version of the calculator or
10. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
![Imperial BMI Units](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/UML%20Activity%20Diagram%20app%202.jpg)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
![Imperial BMI Units](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/UML%20Class%20Diagram%20app%202.png)
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    
Imperial Normal
![BMI Calculator](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/Imperial%20Normal%20app2.png)   
Metric Underweight 
![BMI Calculator](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/Metric%20Underweight%20app2.png)
Imperial Overweight
![BMI Calculator](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/Imperial%20Overweight%20app%202.png)
Metric Obese Class I
![BMI Calculator](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/Metric%20Obese%20Class%20I%20app2.png)
Imperial Obese Class II
![BMI Calculator](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/Imperial%20Obese%20Class%20II%20app%202.png)
Metric Obese Class III
![BMI Calculator](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/Metric%20Obese%20Class%20III%20app%202.png)
Console Validation
![BMI Calculator](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/Console%20Validation%20app%202.png)

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
![Unit Testing](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/unit%20test%202.png)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Imperial BMI = 0 | Stone = 0; Pounds = 0; Feet = 0; Inches = 0 | BMI = 0 Prints an error message | 'Your current BMI is NaN' | Successful |
| 02 | Imperial BMI = 18 | Stone = 9; Pounds = 9; Feet = 6; Inches = 0 | BMI = 18 Prints a message stating they're underweight | BMI = 18.3 'You are underweight.' | Successful |
| 03 | Imperial BMI = 19 | Stone = 10; Pounds = 0; Feet = 6; Inches = 0 | BMI = 19 Prints a message stating they're at a normal weight | BMI = 18.99 'You are a normal weight.' | Successful |
| 04 | Imperial BMI = 24 | Stone = 12; Pounds = 12; Feet = 6; Inches = 0 | BMI = 24 Prints a message stating they're at a normal weight | BMI = 24.4 'You are a normal weight.' | Successful |
| 05 | Imperial BMI = 25 | Stone = 13; Pounds = 3; Feet = 6; Inches = 0 | BMI = 25 Prints a message stating they're overweight | BMI = 25.0 'You are a overweight.' | Successful |
| 06 | Imperial BMI = 29 | Stone = 15; Pounds = 5; Feet = 6; Inches = 0 | BMI = 29 Prints a message stating they're overweight | BMI = 29.1 'You are a overweight.' | Successful |
| 07 | Imperial BMI = 30 | Stone = 11; Pounds = 1; Feet = 5; Inches = 0 | BMI = 30 Prints a message stating they're Obese Class 1 | BMI = 30.2 'You are in obese class 1.' | Successful |
| 08 | Imperial BMI = 34 | Stone = 12; Pounds = 7; Feet = 5; Inches = 0 | BMI = 34 Prints a message stating they're Obese Class 1 | BMI = 34.1 'You are in obese class 1.' | Successful |
| 09 | Imperial BMI = 35 | Stone = 12; Pounds = 12; Feet = 5; Inches = 0 | BMI = 35 Prints a message stating they're Obese Class 2 | BMI = 35.15 'You are in obese class 2.' | Successful |
| 10 | Imperial BMI = 39 | Stone = 14; Pounds = 4; Feet = 5; Inches = 0 | BMI = 39 Prints a message stating they're Obese Class 2 | BMI = 39.0 'You are in obese class 2.' | Successful |
| 11 | Imperial BMI = 40 | Stone = 14; Pounds = 9; Feet = 5; Inches = 0 | BMI = 40 Prints a message stating they're Obese Class 3 | BMI = 40.0 'You are in obese class 3.' | Successful |
| 12 | Imperial BMI = >40 | Stone = 18; Pounds = 0; Feet = 5; Inches = 0 | BMI = >40 Prints a message stating they're Obese Class 3 | BMI = 49.21 'You are in obese class 3. | Successful |
| 13 | Metric BMI = 0 | Centimetres = 0; Kilograms = 0; | BMI = 0 Prints an error message | 'Your current BMI is NaN' | Successful |
| 14 | Metric BMI = 18 | Centimetres = 180; Kilograms = 59; | BMI = 18 Prints a message stating they're underweight | BMI = 18.2 'You are underweight.' | Successful |
| 15 | Metric BMI = 19 | Centimetres = 180; Kilograms = 62; | BMI = 19 Prints a message stating they're at a normal weight | BMI = 19.1 'You are a normal weight.' | Successful |
| 16 | Metric BMI = 24 | Centimetres = 180; Kilograms = 79; | BMI = 24 Prints a message stating they're at a normal weight | BMI = 24.3 'You are a normal weight.' | Successful |
| 17 | Metric BMI = 25 | Centimetres = 180; Kilograms = 82; | BMI = 25 Prints a message stating they're overweight | BMI = 25.3 'You are a overweight.' | Successful |
| 18 | Metric BMI = 29 | Centimetres = 180; Kilograms = 95; = 17 | BMI = 29 Prints a message stating they're overweight | BMI = 29.3 'You are a overweight.'| Successful |
| 19 | Metric BMI = 30 | Centimetres = 180; Kilograms = 98; | BMI = 30 Prints a message stating they're Obese Class 1 | BMI = 30.2 'You are in obese class 1.' | Successful |
| 20 | Metric BMI = 34 | Centimetres = 152; Kilograms = 79; | BMI = 34 Prints a message stating they're Obese Class 1 | BMI = 34.1 'You are in obese class 1.' | Successful |
| 21 | Metric BMI = 35 | Centimetres = 152; Kilograms = 82; = 17 | BMI = 35 Prints a message stating they're Obese Class 2 | BMI = 35.4 'You are in obese class 2.' | Successful |
| 22 | Metric BMI = 39 | Centimetres = 152; Kilograms = 90; | BMI = 39 Prints a message stating they're Obese Class 2 | BMI = 38.9 'You are in obese class 2.' | Successful |
| 23 | 	Metric BMI = 40 | Centimetres = 152; Kilograms = 93; | BMI = 40 Prints a message stating they're Obese Class 3 | BMI = 40.2 'You are in obese class 3.' | Successful |
| 24 | 	Metric BMI = >40 | Centimetres = 152; Kilograms = 120; | BMI = >40 Prints a message stating they're Obese Class 3 | BMI = 51.9 'You are in obese class 3.' | Successful |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Added suggestions on how to lose weight or gain weight for the underweight and overweight
2. The addition of an error message when the user enters an amount to the units above a certain unachievable BMI such as 60, therefore the input would not be infinite to correct inputting mistakes or the incorrect use of the application.
3. Improve the application by presenting the BMI to two decimal points, this would prevent the long numbered BMI measurement that is presented after calculation.
4. Add more input for the user including age or gender for more accurate calculation
5. Create a longer form for the user to fill out and add extra details, including their gender, race and activity level, this would help in deciding the correct information the user would need to move into a healthy weight, it would also present the necessary warnings the user is applicable to.
