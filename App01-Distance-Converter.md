# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Output an error message for an invalid distance entered
4. Convert that distance into feet
5. Output the equivalent distance in feet
6. Input a distance in feet and convert it to miles     
7. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

8. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
9. Prompt the user to select which unit to convert to (Miles, feet or Metres)
10. Convert the from distance entered into the to distance using the selected units.
11. Output the distance in the to distance units.     

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

12. A Mobile Phone App version of the distance converter or
13. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
![Activity Diagram](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/UML%20Activity%20Diagram%20app%201.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*
![Activity Diagram](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/ClassDiagram1.png)


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

Miles to Feet
![Screen Shot](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/miles%20to%20feet.png)
Feet to Miles
![Screen Shot](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/feet%20to%20miles.png)
Miles to Meters
![Screen Shot](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/miles%20to%20metres.png)
Meters to Miles
![Screen Shot](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/metres%20to%20miles.png)
Feet to Meters
![Screen Shot](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/feet%20to%20metres.png)
Meters to Feet
![Screen Shot](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/metres%20to%20feet.png)

### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
![Screen Shot](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/invalid%20distance%20test%20app%201.png)

### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
![Screen Shot](https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/invalid%20choice%20of%20distance%20unit%20test%20app%201.png)

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing]()

*This screen shot needs replacing by the students own unit testing*
(https://github.com/Alih99/ConsoleApps15/blob/master/screenshots/unit%20test%201.png)

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 |Pass |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 |Pass |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1.0 |Pass |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0 |Pass |
| 05 | Miles to Metres | metres = 1.0 | 1609.34 | 1609.34 |Pass |
| 06 | Miles to Metres | metres = 1.0 | 3218.69 |3218.69  |Pass |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 |Pass |
| 08 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 |Pass |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 |3.28084  |Pass |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 |6.56168  |Pass |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0  |Pass |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0  |Pass |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Error Message from VS |System.FormatException: 'Input string was not in a correct format.' |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Error Message |Error Message 'Invalid input' but program is still running with NoUnit as the chosen unit |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Error Message |Error Message 'Invalid input' but program is still running with NoUnit as the chosen unit |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. No Graphic user interface
2. Allow the user to save conversions for future reference, this addition to the web app would encourage users to return to the website.
3. Multiple conversion. The conversion would continue until the user choose the exit option
4. Need validation input to stop the program when there is an error
5. Add an exit option on the menu.
