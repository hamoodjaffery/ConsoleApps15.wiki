# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/App-01%20Class%20Diagram%202.jpg)

*This was completed in Visual Studio which cannot display the relationships and therefore gets less marks (2) than the same diagram completed in Visual Paradigm.*
## Testing: Screen Shots (16 Marks)
![Screen Shot](https:https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Feet%20to%20meters%203.28084.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Feet%20to%20meters%206.56168.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Feet%20to%20miles%2010560.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Feet%20to%20miles%205280.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Invalid%20distance%201.0m.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Invalid%20number%20choice%20%3D%20miles.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Invalid%20unit%2055.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Meters%20to%20Feet%201.0.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Meters%20to%20Feet%202.0.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Meters%20to%20Miles%201609.34.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Meters%20to%20Miles%203218.69.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Miles%20to%20feet%202.0.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Miles%20to%20feet.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Miles%20to%20meters%201.0.PNG)
![Screen Shot](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Miles%20to%20meters%202.0.PNG)

## Unit Testing (24 Marks)
![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | it worked |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | it worked |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1 | it worked |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2  it worked |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609 | it worked |
| 06 | Miles to Metres | miles = 2.0 | 3218.69 | 3218 | it worked |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | it worked |
| 08 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 | it worked |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.281 | it worked |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.562 | it worked |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 0.99 | it worked |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 1.99 | it worked |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | INVALID NUMBER!  | it worked |
| 02 | Invalid unit | choice = 55 | Error Message | Number must be between 1 and 3 | it worked |
| 03 | Invalid number | choice = "miles" | Error Message | INVALID NUMBER!  | it worked |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation
