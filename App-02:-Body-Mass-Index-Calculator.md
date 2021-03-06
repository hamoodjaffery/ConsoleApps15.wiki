# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
![Class diagram Diagram](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Class%20Diagram.png)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

![BMI Calculator](https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20screenshot.PNG)    
### Web Screen Shots (12 Marks)
  

<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Homepage.PNG" />    
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/BAME%20Message%20screenshot.PNG" />    
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Homepage%20screenshot.PNG" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Weight in Kg and height in cm| Kg = 45.5, height = 152.4 | BMI = 19 | BMI = 19.6. You are normal | it worked |
| 02 | Weight in Kg and height in cm | Kg = 45.5, height = 154.9| BMI = 18 | BMI = 19. You are normal | it worked |
| 03 | Weight in Kg and height in cm | Kg = 45.5, height = 157.4| BMI = 18 | BMI = 18.4. You are underweight | it worked |
| 04 | Weight in Kg and height in cm | Kg = 45.5, height = 160| BMI = 17 | BMI = 17.8. You are underweight | it worked |
| 05 | Weight in Kg and height in cm | Kg = 45.5, height = 162.5| BMI = 17 | BMI = 17.2. You are underweight | it worked |
| 06 | Weight in Kg and height in cm | Kg = 45.5, height = 165.1| BMI = 16 | BMI = 16.7. You are underweight | it worked |
| 07 | Weight in Kg and height in cm | Kg = 45.5, height = 167.6| BMI = 16 | BMI = 16.2. You are underweight | it worked |
| 08 | Weight in Kg and height in cm | Kg = 45.5, height = 170.1| BMI = 15 | BMI = 15.7. You are underweight | it worked |
| 09 | Weight in Kg and height in cm | Kg = 45.5, height = 172.7| BMI = 15 | BMI = 15.3. You are underweight | it worked |
| 10 | Weight in Kg and height in cm | Kg = 45.5, height = 175.2| BMI = 14 | BMI = 14.8. You are underweight | it worked |
| 11 | Weight in Kg and height in cm | Kg = 45.5, height = 177.8| BMI = 14 | BMI = 14.4. You are underweight | it worked |
| 12 | Weight in Kg and height in cm | Kg = 45.5, height = 180.3| BMI = 14 | BMI = 14.0 You are underweight | it worked |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | INVALID NUMBER!  | it worked |
| 02 | Invalid unit | choice = 55 | Error Message | Number must be between 1 and 3 | it worked |
| 03 | Invalid number | choice = "miles" | Error Message | INVALID NUMBER!  | it worked |## Testing: Black Box (30 Marks)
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
1. Extension: Used enum class to define weight categories
2. Adding a gender option would probably provide more accuracy
3. Adding the age option will be an added advantage, as the BMI calculator of the NHS
4. Adding the activity level to personalize the test will be a great thing to add
5. Adding how to understand the BMI result will be the main thing that users will look for, without its understanding, no user can understand the benefit of the BMI calculator